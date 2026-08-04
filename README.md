<p align="center">
  <picture>
    <img src="https://raw.githubusercontent.com/zulfanoon49-glitch/Zulfanoon/main/docs/assets/logo-full.svg" alt="Zulfanoon" width="240">
  </picture>
</p>

<p align="center">
  <strong>Productivity Without Limits</strong><br>
  One platform. Multiple tools. Shared infrastructure.<br>
  9 live sites across 9 categories, powered by a single, scalable Django monorepo.
</p>

<p align="center">
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/python-%3E%3D3.12-blue?logo=python&logoColor=white" alt="Python"></a>
  <a href="https://www.djangoproject.com/"><img src="https://img.shields.io/badge/django-5.0%20|%205.1-092e20?logo=django&logoColor=white" alt="Django"></a>
  <a href="https://www.django-rest-framework.org/"><img src="https://img.shields.io/badge/DRF-3.14%20|%203.15-a30000?logo=django" alt="DRF"></a>
  <a href="https://www.postgresql.org/"><img src="https://img.shields.io/badge/postgresql-16-336791?logo=postgresql&logoColor=white" alt="PostgreSQL"></a>
  <a href="https://redis.io/"><img src="https://img.shields.io/badge/redis-7-DC382D?logo=redis&logoColor=white" alt="Redis"></a>
  <a href="https://www.docker.com/"><img src="https://img.shields.io/badge/docker-compose-2496ED?logo=docker&logoColor=white" alt="Docker"></a>
  <a href="https://zulfanoon.com"><img src="https://img.shields.io/badge/status-live-6366f1" alt="Status"></a>
  <a href="https://github.com/zulfanoon49-glitch/Zulfanoon/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="License"></a>
</p>

---

## What is Zulfanoon?

Zulfanoon is a **Django-powered web ecosystem** — a monorepo containing 9 production sites
that share a common authentication layer, database, cache, and deployment pipeline.
Every site is a standalone Django application running in its own Docker container,
connected through a single PostgreSQL cluster with schema-per-site isolation.

From finance calculators to AI tools directories, PDF utilities to CV builders,
the entire platform runs on Contabo VPS behind Cloudflare, orchestrated with
Docker Compose and Nginx.

---

## Live Ecosystem

| # | Site | Domain | Category | Description |
|---|------|--------|----------|-------------|
| 1 | **Main Hub** | [zulfanoon.com](https://zulfanoon.com) | Platform | Central landing, API, docs |
| 2 | **Calculator Hub** | [calc.zulfanoon.com](https://calc.zulfanoon.com) | Finance & Business | Zakat, EMI, tax, salary, inflation, investment, gold rates, prize bond, provident fund, rent-vs-buy, profit calculators |
| 3 | **PDF & Image Tools** | [tools.zulfanoon.com](https://tools.zulfanoon.com) | Utility | Compress, merge, split, rotate, resize, convert PDFs and images |
| 4 | **Dev Tools Hub** | [devtools.zulfanoon.com](https://devtools.zulfanoon.com) | Developer | 30+ browser-based tools: JSON formatter, JWT decoder, regex tester, base64 encoder, UUID generator, hash generator |
| 5 | **AI Directory** | [ai.zulfanoon.com](https://ai.zulfanoon.com) | AI & Tech | Curated directory of 490+ AI tools with categories, comparisons, pricing tiers |
| 6 | **Auth Hub** | [auth.zulfanoon.com](https://auth.zulfanoon.com) | Platform | JWT authentication — login, register, password reset, user profile |
| 7 | **Prompt Library** | [prompts.zulfanoon.com](https://prompts.zulfanoon.com) | AI & Tech | Thousands of prompts for ChatGPT, Claude, Midjourney |
| 8 | **CV Builder** | [craftcv.zulfanoon.com](https://craftcv.zulfanoon.com) | Education & Jobs | ATS-optimized resume builder with 12 designs, real-time preview, Playwright PDF export |
| 9 | **QR Generator** | [qr.zulfanoon.com](https://qr.zulfanoon.com) | Utility | Custom QR codes with gradients, logos, frames — SVG & PNG export |
| 10 | **Media Downloader** | [downloader.zulfanoon.com](https://downloader.zulfanoon.com) | Content & Media | Multi-platform video downloader (YouTube, TikTok, Instagram) with WARP VPN proxy |
| 11 | **Background Remover** | [bgremover.zulfanoon.com](https://bgremover.zulfanoon.com) | Utility | AI background removal, passport photo creator, image resize/convert/compress |

---

## Architecture

```
               ┌─────────────────────────────────────────────────────┐
               │                    Cloudflare CDN                    │
               │              (DNS, DDoS, Cache, SSL)                 │
               └──────────────────────┬──────────────────────────────┘
                                      │
               ┌──────────────────────┴──────────────────────────────┐
               │                  Nginx Reverse Proxy                 │
               │         (Subdomain routing, SSL termination)         │
               └──┬────────┬────────┬────────┬───────────────────┬───┘
                  │        │        │        │                   │
         ┌────────┴──┐ ┌───┴────┐ ┌─┴──────┐┌┴──────────┐ ┌────┴────┐
         │   main    │ │  calc  │ │ tools  ││ devtools  │ │   ai    │
         │  :8001    │ │ :8002  │ │ :8003  ││  :8004    │ │  :8005  │
         └─────┬─────┘ └───┬────┘ └───┬────┘└─────┬─────┘ └────┬────┘
               │            │          │           │             │
               └────────────┴──────────┴───────────┴─────────────┘
                                      │
               ┌──────────────────────┴──────────────────────────────┐
               │              Shared Infrastructure                   │
               │  ┌────────────┐  ┌──────────┐  ┌─────────────────┐  │
               │  │ PostgreSQL │  │  Redis   │  │  Celery Workers │  │
               │  │    16      │  │    7     │  │     5.3         │  │
               │  └────────────┘  └──────────┘  └─────────────────┘  │
               └─────────────────────────────────────────────────────┘
```

### Database Schema Isolation

Each subdomain runs in its own **PostgreSQL schema**. Shared data (users,
auth tokens, subscriptions, analytics) lives in the `public` schema.
Site-specific data is fully isolated. Cross-site communication happens
exclusively through the internal API layer — no cross-schema SQL queries.

### Authentication

JWT tokens delivered via **HttpOnly cookies** scoped to `.zulfanoon.com`.
Log in once, authenticated everywhere. The shared `JWTCookieMiddleware`
reads the cookie and injects it as an `Authorization: Bearer` header on
every request.

### Caching

Three-layer cache strategy:
- **Browser**: Immutable assets cached 1 year, HTML validated via ETag
- **CDN** (Cloudflare): Static assets 1 year, SEO pages 1 hour
- **Application** (Redis): User profiles 15 min, SEO config 1 hour, calculator results 24 hours

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Web Framework** | Django 5.0–5.1, Django REST Framework 3.14–3.15 |
| **Database** | PostgreSQL 16 (schema-per-site isolation) |
| **Cache & Queue** | Redis 7, Celery 5.3 + Celery Beat |
| **Authentication** | JWT via HttpOnly cookies (djangorestframework-simplejwt) |
| **Frontend** | HTML5, Tailwind CSS 3.4, vanilla JavaScript (server-rendered) |
| **Reverse Proxy** | Nginx (subdomain routing, static files, SSL termination) |
| **CDN & DNS** | Cloudflare (Flexible SSL, DDoS protection, caching) |
| **Containerization** | Docker Compose (20 services) |
| **Hosting** | Contabo VPS (4 vCPU, 8GB RAM), Ubuntu |
| **PDF Generation** | Playwright/Chromium sidecar (internal HTTP service) |
| **Image Processing** | Pillow 10.x, rembg ONNX (background removal) |
| **Media Download** | yt-dlp with WARP SOCKS5 proxy + PO Token provider |
| **Payments** | Stripe 9.x |
| **Monitoring** | Sentry SDK 2.x, python-json-logger (structured JSON) |
| **Static Files** | Whitenoise (dev), Nginx alias (prod) |
| **PWA** | Service Worker, Web App Manifest, custom install prompt |
| **Testing** | pytest 8.x, pytest-django 4.8, pytest-cov 5.0 |
| **Code Quality** | black, flake8, isort, mypy |

---

## Key Features

- **Multi-site Monorepo** — 11+ independent Django sites sharing infrastructure, each with its own Docker container, port, and schema
- **Single Sign-On** — JWT auth across all subdomains via `.zulfanoon.com` HttpOnly cookies
- **Schema-per-Site PostgreSQL** — Maximum data isolation with shared public schema for cross-cutting concerns
- **Internal API Layer** — Subdomains call the central API over Docker's internal network (`http://main:8000`)
- **Docker Compose Orchestration** — 20 services including PostgreSQL, Redis, Celery workers, WARP VPN, and Playwright sidecar
- **Progressive Web App** — Offline-capable with service worker, installable on mobile/home screen
- **SEO Optimized** — Server-side rendering, per-page meta tags, JSON-LD schema markup, auto-generated sitemaps
- **Developer Experience** — Single `make dev` to spin up every service, `make deploy calc` for targeted deployments
- **Tailwind CSS** — Utility-first styling with CSS custom properties for theming (dark/light mode)
- **Enterprise-Grade Security** — CSRF protection, rate limiting, input validation, encrypted secrets, GDPR-ready data export

---

## Project Structure

```
Web-EcoSystem/
├── sites/                          # Django applications (one per subdomain)
│   ├── main/                       # Central hub & API (port 8001)
│   ├── calc/                       # Finance calculators (port 8002)
│   ├── tools/                      # PDF & image tools (port 8003)
│   ├── devtools/                   # Developer tools (port 8004)
│   ├── ai/                         # AI tools directory (port 8005)
│   ├── auth/                       # Authentication service (port 8006)
│   ├── prompts/                    # Prompt library (port 8007)
│   ├── cv/                         # Resume builder (port 8008)
│   ├── media/                      # Media downloader (port 8009)
│   ├── admin/                      # Admin dashboard (port 8010)
│   ├── bgremover/                  # Background remover (port 8011)
│   ├── qr/                         # QR code generator (port 8012)
│   ├── pdf/                        # Playwright PDF sidecar (internal)
│   └── bgremover-worker/           # rembg ONNX sidecar (internal)
│
├── shared/                         # Shared Django package
│   ├── core/                       # Auth middleware, models, serializers, permissions
│   ├── ads/                        # Ad management system
│   ├── analytics/                  # Analytics tracking
│   └── seo/                        # Meta tags, sitemaps, schema markup
│
├── templates/                      # Shared Django templates
│   └── shared/
│       ├── base.html               # Base template
│       └── partials/               # Nav, footer, meta, analytics, PWA, cookie consent
│
├── static/shared/                  # Shared static assets
│   ├── css/                        # Tailwind input/output, neon effects, fonts
│   ├── js/                         # Service worker, analytics, theme toggle
│   ├── img/                        # Logos, PWA icons, favicon
│   └── fonts/                      # WOFF2 variable fonts + TTF for PDF rendering
│
├── infrastructure/                 # Deployment configuration
│   ├── docker-compose.yml          # 20-service orchestration
│   ├── nginx/                      # Nginx reverse proxy config (848 lines)
│   └── scripts/                    # Site scaffolding, PWA icon generation
│
├── docs/                           # Comprehensive documentation
│   ├── overview/                   # Architecture, roadmap
│   ├── decisions/                  # 7 Architecture Decision Records
│   ├── api/                        # API documentation (shared + local)
│   ├── development/                # Developer onboarding
│   └── operations/                 # Deployment, scaling guides
│
├── scripts/                        # Utility scripts
│   └── generate_pwa_icons.py       # Auto-hash PWA icon generator
│
├── deploy.sh                       # Full deployment pipeline
├── Makefile                        # Dev, test, lint, build, deploy targets
├── pyproject.toml                  # Project metadata & dependencies
└── requirements.txt                # Python dependencies
```

---

## Getting Started

### Prerequisites

- Python ≥ 3.12
- Docker & Docker Compose
- PostgreSQL 16 (or use the Docker container)
- Redis 7 (or use the Docker container)
- Node.js (for Tailwind CSS compilation)

### Quick Start

```bash
# Clone the repository
git clone https://github.com/zulfanoon49-glitch/Zulfanoon.git
cd Zulfanoon

# Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# .venv\Scripts\activate   # Windows

# Install dependencies
pip install -e shared/
pip install -r requirements.txt

# Install Node.js dependencies for Tailwind
cd static/shared && npm install && cd ../..

# Build Tailwind CSS
make css

# Start all services
make dev
```

Each site runs on its own port — access them at:
- Main Hub: `http://localhost:8001`
- Calculators: `http://localhost:8002`
- PDF Tools: `http://localhost:8003`
- Dev Tools: `http://localhost:8004`
- AI Directory: `http://localhost:8005`
- Auth: `http://localhost:8006`
- Prompt Library: `http://localhost:8007`
- CV Builder: `http://localhost:8008`
- Media Downloader: `http://localhost:8009`
- Admin Dashboard: `http://localhost:8010`
- Background Remover: `http://localhost:8011`
- QR Generator: `http://localhost:8012`

### Running Tests

```bash
make test              # Run all tests
make test-site SITE=calc  # Run tests for a specific site
make lint              # Run black, flake8, isort, mypy
make ci                # Full CI pipeline (lint + typecheck + test)
```

### Scaffolding a New Site

```bash
make new-site SITE=mysite
```

This creates the full directory structure, `settings.py`, `urls.py`, `wsgi.py`,
`Dockerfile`, `.env.example`, and `requirements.txt` for a new subdomain site.

---

## Makefile Reference

| Command | Description |
|---------|-------------|
| `make dev` | Start all services via Docker Compose |
| `make test` | Run pytest across main, calc, auth |
| `make test-site SITE=calc` | Run tests for a specific site |
| `make lint` | Run black, flake8, isort, mypy |
| `make format` | Auto-format with black + isort |
| `make typecheck` | Run mypy type checking |
| `make build` | Build all Docker images |
| `make build-site SITE=calc` | Build a single site's image |
| `make deploy SITE=calc` | Deploy a single site to production |
| `make deploy all` | Deploy every site |
| `make css` | Build Tailwind output.css |
| `make css-watch` | Watch mode for Tailwind |
| `make collectstatic` | Run collectstatic for main + calc |
| `make migrate` | Run database migrations |
| `make new-site SITE=mysite` | Scaffold a new subdomain site |
| `make clean` | Remove all containers, volumes, images |
| `make ci` | Full CI pipeline |

---

## Deployment

Zulfanoon runs on a **Contabo VPS** (4 vCPU, 8GB RAM, Ubuntu) behind **Cloudflare**.

### Production Stack

- **20 Docker containers** orchestrated via Docker Compose
- **Nginx** reverse proxy handles subdomain routing, static file serving, and SSL
- **Cloudflare Flexible SSL** at the edge (Let's Encrypt certs issued for Full Strict upgrade)
- **Deployment** via `./deploy.sh` — git push, VPS pull, Docker build, health check

### Deploy a Site

```bash
# Deploy a single site
./deploy.sh calc

# Deploy multiple sites
./deploy.sh calc auth main tools

# Deploy everything
./deploy.sh all

# Rebuild CSS only (no Docker rebuild)
./deploy.sh --css-only
```

### Port Map

| Site | Port |
|------|------|
| main | 8001 |
| calc | 8002 |
| tools | 8003 |
| devtools | 8004 |
| ai | 8005 |
| auth | 8006 |
| prompts | 8007 |
| cv | 8008 |
| media | 8009 |
| admin | 8010 |
| bgremover | 8011 |
| qr | 8012 |

---

## Roadmap

### Now Live — 11 Sites

All 11 production sites listed above are live and serving traffic.

### Coming Soon — 31 Planned

| Category | Planned Sites |
|----------|--------------|
| **Content & Media** | Tech News, Listicle & Rankings, Newsletter Digest |
| **Finance & Business** | Stock & Crypto Tracker, Business Name Generator, Freelancer Invoice Tool, Ecom Research Tool |
| **AI & Tech** | AI Writing Assistant, No-Code Directory |
| **Utility** | Language Tools, Color Palette Tools, Text Tools |
| **Education & Jobs** | Remote Job Board, Course Aggregator, Interview Prep, Scholarship Finder |
| **Health & Fitness** | Health Info Portal, Meal Planner, Workout Planner, Mental Health Hub |
| **Legal & Government** | Legal Document Generator, Tax Guide, Visa & Immigration Guide |
| **Lifestyle** | Events & Concerts, Connections, Poetry Library |
| **SaaS Micro-Products** | Link in Bio, Appointment Booking, URL Shortener, Feedback & Surveys, Social Scheduler |

---

## Decision Records

Zulfanoon maintains Architecture Decision Records (ADRs) to document key
technical choices:

| # | Decision | Date |
|---|----------|------|
| 001 | Monorepo Structure | 2026-05-21 |
| 002 | Django API Pattern | 2026-05-21 |
| 003 | Supabase-first, PostgreSQL later | 2026-05-21 |
| 004 | CI/CD Pipeline Strategy | 2026-05-21 |
| 005 | JWT Auth Cookie Strategy | 2026-05-21 |
| 006 | HTML5 + Tailwind Server-Rendered | 2026-05-21 |
| 007 | Docker Per Site | 2026-05-21 |

---

## Contributing

Contributions are welcome! Whether it's a new tool idea, a bug fix, or
documentation improvement — check the [issues page](https://github.com/zulfanoon49-glitch/Zulfanoon/issues)
or submit a pull request.

### Development Workflow

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-tool`)
3. Run `make lint` and `make test` to verify your changes
4. Commit and push
5. Open a pull request

### Request a Tool

Have an idea for a new tool? Submit it at [zulfanoon.com/#request](https://zulfanoon.com/#request).

---

## Connect

<p align="center">
  <a href="https://zulfanoon.com">Website</a> &nbsp;·&nbsp;
  <a href="https://zulfanoon.com/about/">About</a> &nbsp;·&nbsp;
  <a href="https://zulfanoon.com/contact/">Contact</a> &nbsp;·&nbsp;
  <a href="https://github.com/zulfanoon49-glitch/Zulfanoon">GitHub</a> &nbsp;·&nbsp;
  <a href="https://twitter.com/">Twitter</a> &nbsp;·&nbsp;
  <a href="https://linkedin.com/">LinkedIn</a>
</p>

---

<p align="center">
  <sub>Built with Django. Hosted with Docker. Delivered by Cloudflare.</sub>
</p>
