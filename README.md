# Solid Wood Dining Co. — Custom Dining Set Customiser

A self-contained static prototype of a "Design Your Custom Dining Set" product
customiser for Solid Wood Dining Co. Everything (markup, styling, and
interactivity) lives in a single [`index.html`](index.html) — no build step and
no local dependencies. Fonts are loaded from Google Fonts at runtime.

## Run locally

Open `index.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy to Vercel

This repo is configured for **zero-config static hosting** on Vercel
(`index.html` is served at `/`; see [`vercel.json`](vercel.json)).

1. Push this repo to GitHub (already done if you're reading this on GitHub).
2. Go to [vercel.com/new](https://vercel.com/new) and **Import** the
   `tusharITG/solidwood` repository.
3. Leave the defaults — Framework Preset: **Other**, no build command, no
   output directory override.
4. Click **Deploy**.

Every push to `main` then triggers an automatic production deployment, and pull
requests get preview URLs.
