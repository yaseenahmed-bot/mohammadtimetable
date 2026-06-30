# AS Biology — Exam Run-In (web app)

A small installable web app: the AQA AS Biology revision roadmap with two live exam
countdowns, tickable tasks, and progress saved on the device.

## What's in here

```
biology-roadmap/
├─ index.html              ← the whole app (HTML + CSS + JS inline)
├─ manifest.webmanifest    ← makes it installable as an app
├─ sw.js                   ← service worker (offline + installability)
├─ icon-192.png
├─ icon-512.png
├─ apple-touch-icon.png    ← icon used by Safari "Add to Dock"
└─ favicon-32.png
```

No build step. It's a static site — every file just needs to be served together.

---

## Deploy to Vercel

### Option A — GitHub → Vercel (recommended, gives you a permanent URL)
1. Create a new GitHub repo and upload **all** the files above (keep them at the repo root,
   not inside a subfolder).
2. Go to **vercel.com → Add New… → Project → Import** your repo.
3. Framework preset: **Other**. Leave build command empty, output directory empty/root.
4. Click **Deploy**. You'll get a URL like `https://as-biology.vercel.app`.

### Option B — Vercel CLI (fastest)
```bash
npm i -g vercel        # once
cd biology-roadmap
vercel                 # follow prompts; then:
vercel --prod          # for the live URL
```

> Tip: serve over **https** (Vercel does this automatically). The "install / add to dock"
> options and offline caching only appear on https (or on `localhost`), never on a
> `file://` path opened directly.

---

## Add it to the macOS dock

**Safari (macOS Sonoma 14+):**
1. Open your Vercel URL in Safari.
2. **File → Add to Dock…** (or the Share button → Add to Dock).
3. Confirm the name/icon → **Add**. It now launches in its own window with the DNA icon,
   and you can keep it in the dock.

**Chrome / Edge:**
1. Open the URL.
2. Click the **install icon** in the address bar (or ⋮ menu → **Cast, save and share → Install page as app…**).
3. The app gets its own window; right-click its dock icon → **Options → Keep in Dock**.

---

## Notes
- **Progress** is stored in the browser's `localStorage`, per device/browser. It persists
  when the app is closed and reopened. "Reset progress" clears it.
- The two countdowns target **Thu 9 Jul 2026, 12:00** and **Thu 16 Jul 2026, 12:00**,
  using the device's local time. To change dates/times, edit the `EXAM1` / `EXAM2` lines
  near the bottom of `index.html`.
- To change any task or link, edit `index.html` directly. If you change a task's wording,
  its saved tick resets (tasks are keyed by their text) — expected and harmless.
- Bumped the app or want users to get the new version offline? Increment `CACHE`
  (e.g. `bio-roadmap-v2`) in `sw.js`.
