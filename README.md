# Booking System — Spring Boot MVP

A production-ready, full-stack booking platform built with Java 17, Spring Boot 3, PostgreSQL, and React. Designed for appointment scheduling, service provider management, and customer bookings — with a complete admin console.

**Tech stack:** Java 17 · Spring Boot 3.2 · Spring Security 6 · JWT · PostgreSQL 16 · React 19 · TypeScript · Ant Design · Docker Compose

---

## Features

### User Roles

| Role | Capabilities |
|------|-------------|
| **USER** | Browse slots, create & cancel bookings, receive notifications |
| **PROVIDER** | All USER permissions + create / update / delete own time slots |
| **ADMIN** | Full access: manage all slots & bookings, assign roles, view system logs |

### Core Functionality

- **JWT Authentication** — Stateless auth with HS512, 24-hour token expiry
- **Time Slot Management** — Providers publish availability; slots carry `AVAILABLE` / `BOOKED` status
- **Booking Engine** — Reserve and cancel slots; full status lifecycle (`UPCOMING` → `COMPLETED` / `CANCELLED`)
- **Conflict Prevention** — Pessimistic locking (`SELECT FOR UPDATE`) prevents concurrent double-bookings
- **Cascade Cancellation** — Deleting or updating a booked slot automatically cancels the associated booking and notifies the user
- **Notification System** — In-app notifications for booking created / cancelled events
- **Admin Console** — Force-cancel bookings, update any slot, assign user roles, query audit logs
- **Audit Logging** — AOP-based request logging with level / time-range filtering

---

## Quick Start

### Run with Docker (recommended)

```bash
git clone <repo-url>
cd booking-system
docker compose up -d
```

App is available at **http://localhost:8080**

### Run Locally (Development)

**Backend:**
```bash
cd backend
mvn spring-boot:run
# Requires PostgreSQL running on localhost:5432
```

**Frontend:**
```bash
cd frontend
npm install
npm run dev
# Dev server at http://localhost:5173 (proxies /api → :8080)
```

---

## Project Structure

```
booking-system/
├── backend/                          # Spring Boot application
│   └── src/main/java/com/booking/
│       ├── auth/                     # JWT auth — register & login
│       ├── booking/                  # Booking entity, service, controller
│       ├── slot/                     # TimeSlot entity, service, controller
│       ├── notification/             # In-app notification system
│       ├── admin/                    # Admin-only endpoints
│       ├── log/                      # AOP-based system logging
│       ├── common/                   # ApiResponse, BusinessException, BaseEntity
│       ├── config/                   # Spring Security config, SPA fallback
│       └── jwt/                      # JwtUtil, JwtAuthFilter
├── frontend/                         # React + TypeScript SPA
│   └── src/
│       ├── pages/                    # auth/, user/, admin/ pages
│       ├── api/                      # Axios API layer
│       ├── store/                    # Zustand state (auth, notifications)
│       └── components/               # Layout, NotificationBell, ProtectedRoute
└── docker-compose.yml
```

**Design patterns:** Layered architecture (Controller → Service → Repository), Repository pattern, DTO mapping at boundaries, Global exception handler, AOP auditing.

---

## API Reference

All responses use a consistent envelope:

```json
{
  "success": true,
  "data": { ... },
  "message": null,
  "errorCode": null
}
```

All protected endpoints require the header:
```
Authorization: Bearer <jwt_token>
```

---

### Authentication

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/auth/register` | — | Register new user |
| POST | `/api/auth/login` | — | Login, receive JWT |

**Request:**
```json
{ "username": "alice", "email": "alice@example.com", "password": "Secret123!" }
```

**Response:**
```json
{ "token": "eyJhbGci...", "userId": 1, "username": "alice", "role": "USER" }
```

---

### Time Slots

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/slots` | Any | List slots (optional `?start=&end=` filter) |
| POST | `/api/slots` | PROVIDER / ADMIN | Create a slot |
| PUT | `/api/slots/{id}` | Owner / ADMIN | Update slot; auto-cancels booking if BOOKED |
| DELETE | `/api/slots/{id}` | Owner / ADMIN | Delete slot; auto-cancels booking if BOOKED |

**Create / Update request:**
```json
{
  "title": "Consultation",
  "startTime": "2026-04-10T09:00:00Z",
  "endTime":   "2026-04-10T10:00:00Z"
}
```

---

### Bookings

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/bookings` | User | My bookings (optional `?status=UPCOMING`) |
| GET | `/api/bookings/upcoming` | User | Upcoming bookings only |
| POST | `/api/bookings` | User | Reserve a slot |
| PUT | `/api/bookings/{id}/cancel` | Owner | Cancel own booking |

**Create booking request:**
```json
{ "slotId": 3, "contactName": "Alice Smith", "note": "Please confirm location" }
```

**Booking statuses:** `UPCOMING` → `COMPLETED` / `CANCELLED`

---

### Notifications

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/notifications` | User | All notifications |
| GET | `/api/notifications/unread-count` | User | Unread count |
| PUT | `/api/notifications/{id}/read` | User | Mark one as read |
| PUT | `/api/notifications/read-all` | User | Mark all as read |

---

### Admin *(ADMIN role required)*

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/admin/slots` | All slots |
| PUT | `/api/admin/slots/{id}` | Update any slot |
| GET | `/api/admin/bookings` | All bookings |
| PUT | `/api/admin/bookings/{id}/cancel` | Force-cancel any booking |
| PUT | `/api/admin/users/{id}/role` | Assign role (`USER` / `PROVIDER` / `ADMIN`) |
| GET | `/api/admin/logs` | System logs (`?level=&start=&end=`) |

---

## Security

- **Password hashing:** BCrypt
- **Token algorithm:** HMAC-SHA512 (HS512), 24-hour expiry
- **Authorization:** Method-level `@PreAuthorize` with Spring Security 6
- **Double-booking prevention:** Pessimistic DB-level locking
- **Admin guard:** Cannot modify another ADMIN's role

---

## Data Model

```
users ──< time_slots     (owner: PROVIDER / ADMIN)
users ──< bookings       (booker: USER)
time_slots ──< bookings  (one slot → at most one UPCOMING booking)
users ──< notifications
```

**Slot ↔ Booking sync:**
- Book a slot → slot becomes `BOOKED`
- Cancel booking → slot returns to `AVAILABLE`
- Delete / update a BOOKED slot → booking auto-cancelled + notification sent

---

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `SPRING_DATASOURCE_URL` | `jdbc:postgresql://postgres:5432/booking_db` | DB URL |
| `SPRING_DATASOURCE_USERNAME` | `booking_user` | DB user |
| `SPRING_DATASOURCE_PASSWORD` | `booking_pass` | DB password |
| `JWT_SECRET` | *(see application.yml)* | HS512 signing key (≥ 256 bits) |
| `JWT_EXPIRATION` | `86400000` | Token TTL in ms (24 h) |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Java 17 |
| Framework | Spring Boot 3.2.3 |
| Security | Spring Security 6.2 + JJWT 0.12.5 |
| Persistence | Spring Data JPA + Hibernate 6.4 |
| Database | PostgreSQL 16 |
| Frontend | React 19 + TypeScript + Vite 8 |
| UI Components | Ant Design 6 |
| State Management | Zustand 5 |
| HTTP Client | Axios |
| Container | Docker + Docker Compose |
| Build Tool | Maven 3 |
