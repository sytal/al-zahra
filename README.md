# Al Zahra Institute

Online institute platform for **Al Zahra Institute**: a public website for articles, research, courses and resources, a student area with course progress and certificates, and a Filament admin panel to manage everything.

Repository: `sytal/al-zahra` (public) · Branch for the public pages: `phase-1-public-pages`

## Screenshots

**Home page**

![Home page](docs/screenshots/01-home.png)

**Admin login**

![Admin login](docs/screenshots/02-admin-login.png)

**Admin dashboard**

![Admin dashboard](docs/screenshots/03-admin-dashboard.png)

**Admin: articles**

![Admin: articles](docs/screenshots/04-admin-articles.png)

**Admin: courses**

![Admin: courses](docs/screenshots/05-admin-courses.png)


## Features

- **Articles** with categories, tags and publishing workflow
- **Research papers** and downloadable **resources**
- **Courses** with lessons, enrollments and per-lesson progress
- **Consultations**: visitors request a consultation, admins respond
- **Certificates**: PDF generation (DomPDF) with a verification code
- **Directors / team** profiles, contact messages, newsletter subscribers
- **Multi-language** content: English, Urdu, Hindi, Farsi and Roman Urdu (RTL aware)
- Roles and permissions (director, admin, editor, student), activity log, media library, sitemap generation
- Admin panel at `/admin` (Filament)

## Tech stack

Laravel 13 · PHP 8.3 · Livewire 4 · Filament 5 · Tailwind CSS 4 · Vite · Spatie packages (permission, medialibrary, activitylog, sitemap, translatable) · barryvdh/laravel-dompdf · SQLite by default

## Getting started

### Requirements

- PHP 8.3+ with the usual Laravel extensions (`mbstring`, `xml`, `curl`, `zip`, `gd`, `intl`, `bcmath`, `pdo_sqlite`)
- Composer 2
- Node.js 20+ and npm
- SQLite (no server needed)

### Clone and install

```bash
git clone https://github.com/sytal/al-zahra.git al-zahra
cd al-zahra

composer install
npm install

cp .env.example .env
php artisan key:generate
```

### Database (SQLite)

The default `.env` uses SQLite. Create the file once:

```bash
touch database/database.sqlite
```

### Migrate and seed

```bash
php artisan migrate --seed
```

### Run

```bash
php artisan serve          # http://127.0.0.1:8001
npm run dev                # Vite dev server on port 5101 (hot reload)
# or build assets once:
# npm run build
```

`php artisan serve` already uses port **8001** because `.env` contains `SERVER_PORT=8001`. See [Ports](#ports).

Open <http://127.0.0.1:8001> for the site and <http://127.0.0.1:8001/admin/login> for the admin panel.

## Default logins (local demo data)

Created by `php artisan migrate --seed`. **Change these before any real deployment.**

| Role | Email | Password |
|---|---|---|
| Admin | `admin@alzahra.institute` | `password` |
| Director | `director@alzahra.institute` | `password` |
| Editor | `editor@alzahra.institute` | `password` |
| Student | `student@alzahra.institute` | `password` |

## Ports

Every project in this workspace has its own fixed port, so they can all run at the same time.

| Service | Port |
|---|---|
| Laravel (`php artisan serve`) | 8001 |
| Vite dev server | 5101 |

## Useful commands

```bash
php artisan test                      # Pest tests
php artisan sitemap:generate          # regenerate sitemap.xml
php artisan storage:link              # public storage symlink (uploads)
composer run dev                      # server + queue + logs + vite together
```

## Project standards

Architecture rules, naming, folder structure and the module list are written down in `docs/CLAUDE.md` and `.claude/rules/`.
