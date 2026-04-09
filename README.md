<div align="center">

# 🔗 URL Shortener

**Production-ready URL shortener with click analytics**

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?style=flat-square&logo=postgresql&logoColor=white)](https://postgresql.org)
[![Redis](https://img.shields.io/badge/Redis-7-DC382D?style=flat-square&logo=redis&logoColor=white)](https://redis.io)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)](https://docker.com)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

[Features](#-features) · [Quick Start](#-quick-start) · [API](#-api-reference) · [Architecture](#-architecture)

</div>

---

## ✨ Features

- 🔗 **Shorten any URL** — instant short links with random or custom aliases
- 📊 **Click analytics** — browser, OS, referrer, clicks over time
- 🔐 **JWT Authentication** — register, login, manage your own links
- ⚡ **Redis caching** — fast redirects without hitting the database every time
- 🛡️ **Rate limiting** — 30 requests/min per IP via Redis
- ⏰ **Link expiration** — set optional expiry dates on any link
- 🐳 **Docker ready** — one command to run everything
- ✅ **Test suite** — pytest with async tests and in-memory SQLite

---

## 🏗️ Architecture

```
Client
  │
  ▼
FastAPI  (:8000)
  ├── POST /links/         → Create short link
  ├── GET  /{code}         → Redirect  (Redis first, then DB)
  ├── GET  /stats/{code}   → Click analytics
  └── POST /auth/*         → Register / Login
         │
    ┌────┴────┐
    │         │
PostgreSQL   Redis
(main data)  (cache + rate limit)
```

**Redirect flow:**
```
GET /{code}
  └─▶ Redis cache?
        ├── HIT  ──▶ 302 Redirect + record click
        └── MISS ──▶ PostgreSQL query ──▶ cache ──▶ 302 Redirect
```

---

## 🗄️ Database Schema

```
┌─────────────────────────┐        ┌──────────────────────────────────┐
│          users          │        │              links               │
├─────────────────────────┤        ├──────────────────────────────────┤
│ id            INTEGER PK│◀───┐   │ id            INTEGER PK         │
│ email         TEXT UNIQUE│   └───│ owner_id      INTEGER FK(users)  │
│ hashed_password TEXT    │       │ original_url  TEXT               │
│ is_active     BOOLEAN   │       │ short_code    TEXT UNIQUE        │
│ created_at    TIMESTAMP │       │ custom_alias  TEXT UNIQUE        │
└─────────────────────────┘       │ expires_at    TIMESTAMP          │
                                   │ created_at    TIMESTAMP          │
                                   └──────────────┬───────────────────┘
                                                  │
                                   ┌──────────────▼───────────────────┐
                                   │             clicks               │
                                   ├──────────────────────────────────┤
                                   │ id            INTEGER PK         │
                                   │ link_id       INTEGER FK(links)  │
                                   │ ip_address    TEXT               │
                                   │ browser       TEXT               │
                                   │ os            TEXT               │
                                   │ referer       TEXT               │
                                   │ clicked_at    TIMESTAMP          │
                                   └──────────────────────────────────┘
```

---

## 🚀 Quick Start

### With Docker (recommended)

```bash
# 1. Clone the repo
git clone https://github.com/yourusername/url-shortener.git
cd url-shortener

# 2. Configure environment
cp .env.example .env

# 3. Run everything
docker compose up --build
```

> API → **http://localhost:8000** · Swagger docs → **http://localhost:8000/docs**

### Local setup (without Docker)

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # edit DATABASE_URL and REDIS_URL
uvicorn app.main:app --reload
```

---

## 📡 API Reference

### Auth

| Method | Endpoint | Body | Description |
|--------|----------|------|-------------|
| `POST` | `/auth/register` | `{email, password}` | Create account |
| `POST` | `/auth/login` | form: `username, password` | Get JWT token |

### Links

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `POST` | `/links/` | optional | Create short link |
| `GET`  | `/links/my` | ✅ | List your links |
| `GET`  | `/{code}` | — | Redirect to original URL |

### Stats

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `GET` | `/stats/{code}` | ✅ | Click analytics |

### Example — create a link

```bash
curl -X POST http://localhost:8000/links/ \
  -H "Content-Type: application/json" \
  -d '{"original_url": "https://google.com", "custom_alias": "g"}'
```

```json
{
  "id": 1,
  "short_code": "g",
  "short_url": "http://localhost:8000/g",
  "original_url": "https://google.com",
  "click_count": 0,
  "created_at": "2025-01-01T12:00:00"
}
```

### Example — analytics

```bash
curl http://localhost:8000/stats/g \
  -H "Authorization: Bearer <your_token>"
```

```json
{
  "total_clicks": 42,
  "unique_ips": 15,
  "clicks_by_browser": { "Chrome": 28, "Firefox": 10, "Safari": 4 },
  "clicks_by_os": { "Windows": 20, "macOS": 14, "Linux": 8 },
  "clicks_over_time": [
    { "date": "2025-01-01", "count": 10 },
    { "date": "2025-01-02", "count": 32 }
  ]
}
```

---

## 🧪 Tests

```bash
pytest tests/ -v
```

```
tests/test_links.py::test_health               PASSED
tests/test_links.py::test_register_and_login   PASSED
tests/test_links.py::test_create_short_link    PASSED
tests/test_links.py::test_redirect             PASSED
tests/test_links.py::test_custom_alias         PASSED
```

---

## ⚙️ Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `DATABASE_URL` | `postgresql+asyncpg://...` | PostgreSQL connection |
| `REDIS_URL` | `redis://redis:6379` | Redis connection |
| `SECRET_KEY` | — | JWT secret — **change in production** |
| `BASE_URL` | `http://localhost:8000` | Used to build short URLs |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `1440` | Token TTL (24h) |

---

## 📁 Project Structure

```
url-shortener/
├── app/
│   ├── api/routes/
│   │   ├── auth.py          # register, login
│   │   ├── links.py         # create link, list my links
│   │   ├── redirect.py      # /{code} redirect with Redis cache
│   │   └── stats.py         # click analytics
│   ├── core/
│   │   ├── config.py        # settings from .env
│   │   ├── security.py      # JWT + bcrypt
│   │   └── rate_limit.py    # Redis rate limiter
│   ├── db/
│   │   ├── base.py          # SQLAlchemy declarative base
│   │   └── session.py       # async session factory
│   ├── models/
│   │   ├── user.py          # User ORM model
│   │   └── link.py          # Link + Click ORM models
│   ├── schemas/
│   │   └── schemas.py       # Pydantic schemas
│   ├── services/
│   │   ├── link.py          # link business logic
│   │   ├── user.py          # user business logic
│   │   └── cache.py         # Redis helpers
│   └── main.py
├── tests/
│   └── test_links.py
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
└── .env.example
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | FastAPI + Uvicorn |
| Database | PostgreSQL 16 + SQLAlchemy 2.0 (async) |
| Cache | Redis 7 |
| Auth | JWT · python-jose · passlib/bcrypt |
| Testing | pytest · pytest-asyncio · httpx |
| Containerization | Docker + Docker Compose |

---

<div align="center">
Built with ❤️ using FastAPI, PostgreSQL and Redis
</div>
