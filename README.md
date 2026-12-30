# Prakritik Organic — 3D Honey Showcase

Interactive Three.js showcase website for **প্রাকৃতিক (Prakritik Organic)** featuring five raw Bangladeshi honey varieties, custom 3D bottle silhouettes, scroll-driven 360° product rotation, and foreground overlapping typography.

**Live site:** https://prakritik-organic.web.app

## Files

- `index.html` — Single-file HTML, CSS, Three.js 3D scene, variety data, and WhatsApp order drawer (loads Three.js, Lenis, and Google Fonts from CDNs; no build step required)
- `assets/poster-desktop.webp` — Desktop fallback/loading poster
- `assets/poster-mobile.webp` — Mobile fallback/loading poster
- `firebase.json` — Firebase Hosting configuration
- `.firebaserc` — Default Firebase project alias (`prakritik-organic`)

## Run locally

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000` in your browser. Serving over HTTP is recommended over double-clicking `index.html` so ES module imports and WebGL textures load cleanly.

## Deploy to Firebase Hosting

```bash
firebase deploy --only hosting
```

If you deploy a fork to your own Firebase project, update `"default"` in `.firebaserc` to your own project ID (or pass `--project <your-project-id>`).
