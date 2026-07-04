# PDF Email Extractor

A full-stack web app that crawls an entire website, discovers every PDF on it,
extracts text (with OCR fallback for scanned PDFs), pulls out email addresses,
and exports everything to Excel/CSV — with a live real-time dashboard.

```
pdf-email-extractor/
├── backend/     Node.js + Express + Socket.io API, SQLite storage
└── frontend/    React + Tailwind dashboard
```

## 1. Features implemented

- **Crawling**: same-domain BFS crawl (pagination, archives, issues, articles,
  any internal link), external domains skipped, duplicate URLs prevented,
  live progress over WebSockets, pause / resume / stop.
- **PDF discovery**: every `<a href>` ending in `.pdf` (or served with a PDF
  content-type) is captured and de-duplicated across the whole crawl.
- **PDF processing**: downloads each PDF, extracts embedded text with
  `pdf-parse`; if a PDF looks scanned (very little embedded text), it is
  rasterized page-by-page (`pdf-poppler`) and OCR'd with `tesseract.js`.
  Failures on one PDF never stop the rest of the crawl.
- **Email extraction**: regex + validation (RFC-ish format check, rejects
  obvious false positives like `image.png`), records email, PDF URL, source
  page URL, domain, and timestamp; duplicates are flagged, not discarded.
- **Excel export**: `.xlsx` with 3 sheets — `Emails` (unique), `Duplicate
  Emails`, and `Summary` (pages crawled, PDFs found, total/unique/duplicate
  emails). CSV export also available.
- **Dashboard**: URL input, Start/Pause/Resume/Stop, live stats cards,
  progress bar, live log console (via WebSockets), searchable/filterable
  email results table, Excel/CSV download buttons.
- **Performance & resilience**: concurrent page queue and PDF queue
  (`p-queue`), automatic retries with exponential backoff, small delay
  between requests (basic rate limiting), hard caps on page/PDF counts to
  bound memory use on very large sites, SQLite for durable, memory-light
  storage of pages/PDFs/emails/logs.
- **Security**: URL validation before crawling, blocks localhost/private-IP
  targets (basic SSRF guard), optional robots.txt compliance, request
  timeouts on every network call.
- **Extra**: crawl history endpoint, "Resume Crawl (New Session)" button to
  re-run a crawl against the same root URL after a stop, per-crawl PDF
  processing history and failed-page/PDF error report endpoints, search/filter
  on the emails table.

> Note on "resume interrupted crawls": in-memory queues can't be perfectly
> restored after a server restart, so **Resume** re-launches a fresh crawl
> session against the same root URL (previous data stays queryable/exportable
> under its original crawl ID). Live progress (pause/resume mid-session)
> works exactly as expected while the server process is running.

## 2. Requirements

- Node.js 18+
- For OCR of scanned PDFs: **poppler-utils** must be installed on the host
  (used by `pdf-poppler` to rasterize PDF pages to PNG before OCR):
  - macOS: `brew install poppler`
  - Ubuntu/Debian: `sudo apt-get install poppler-utils`
  - Windows: install poppler and add its `bin` folder to PATH
  If poppler isn't available, the app still works fine for normal
  (text-based) PDFs — OCR is simply skipped with a warning in the logs.

## 3. Setup

### Backend

```bash
cd backend
cp .env.example .env
npm install
npm start          # or: npm run dev  (with nodemon)
```

The API + WebSocket server starts on `http://localhost:5000`. SQLite data,
temp files, and generated exports are stored under `backend/data/` (created
automatically).

### Frontend

```bash
cd frontend
cp .env.example .env
npm install
npm start
```

Opens the dashboard at `http://localhost:3000`.

## 4. Usage

1. Open the dashboard, enter a URL (e.g. `https://ijddt.com/`), optionally
   toggle "Respect robots.txt", click **Start Crawl**.
2. Watch pages/PDFs/emails counters and the live log console update in real
   time as the crawl proceeds.
3. Use **Pause / Resume / Stop** to control the crawl.
4. Once PDFs finish processing, use the search box and filter dropdown
   (unique / duplicates / all) on the emails table to explore results.
5. Click **Download Excel** (or **CSV**) to export.

## 5. API summary

| Method | Endpoint                         | Purpose                          |
|--------|-----------------------------------|-----------------------------------|
| POST   | `/api/crawl/start`                | Start a new crawl                |
| POST   | `/api/crawl/:id/pause`            | Pause a running crawl            |
| POST   | `/api/crawl/:id/resume`           | Resume a paused crawl            |
| POST   | `/api/crawl/:id/stop`             | Stop a crawl                     |
| POST   | `/api/crawl/:id/relaunch`         | Re-run crawl on the same URL     |
| GET    | `/api/crawl/:id/status`           | Current crawl status/stats       |
| GET    | `/api/crawl/:id/logs`             | Recent logs (for reconnect)      |
| GET    | `/api/crawl`                      | Crawl history                    |
| GET    | `/api/emails/:id?q=&domain=&duplicates=` | Search/filter emails       |
| GET    | `/api/emails/:id/pdfs`            | PDF processing/download history  |
| GET    | `/api/emails/:id/errors`          | Failed pages / failed PDFs       |
| GET    | `/api/export/:id/excel`           | Download Excel export            |
| GET    | `/api/export/:id/csv`             | Download CSV export              |

WebSocket events (namespaced by joining the room `crawlId`): `stats`,
`status`, `log`.

## 6. Notes & responsible use

- Always crawl only sites you own or have permission to crawl.
- Respect `robots.txt` where required (enabled by default in the UI).
- Hard caps (`MAX_PAGES_HARD_CAP`, `MAX_PDFS_HARD_CAP`) protect against
  runaway crawls on very large sites — tune them in `backend/.env`.
- MongoDB was listed as an alternative datastore in the spec; SQLite
  (via `better-sqlite3`) was used here for a zero-config, file-based setup
  that's easy to run locally. Swapping in MongoDB would mean replacing
  `backend/src/db/database.js` and the `db.prepare(...)` calls with a
  Mongoose/MongoDB equivalent — the rest of the app is storage-agnostic.
