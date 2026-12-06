# TESTlabs — Multi-Simulator Static Web Platform

A fast, mobile-first multi-simulator hub inspired by Neal.fun's playful card-grid UX and PhET's interactive lab workspaces. Built with clean HTML5, CSS3, and modular Vanilla JavaScript with zero backend dependencies — ready for **GitHub Pages** or **Cloudflare Pages**.

## Project Structure

```text
/
├── index.html                            # Main Hub (header search, theme toggle, category pills, card grid, AdSense slots)
├── 404.html                              # Custom 404 page
├── .nojekyll                             # Disables Jekyll processing on GitHub Pages
├── robots.txt
├── sitemap.xml
├── css/
│   ├── global.css                        # Shared design system, dark/light tokens, card grid, ad slots, legal page prose
│   └── simulator.css                     # Lab stage, PhET-style control deck, telemetry strip & SEO article layout
├── data/
│   └── simulators.json                   # Central simulator registry (title, hook, category, emoji, route, tag)
├── js/
│   ├── theme.js                          # Early dark/light theme initializer (prevents FOUC)
│   ├── layout.js                         # Shared header, search bar, mobile drawer & footer
│   ├── hub.js                            # Fetches simulators.json, powers search, category pills & grid rendering
│   └── simulator-base.js                 # Shared HiDPI Canvas engine (ResizeObserver, pause/reset, fullscreen, pointer input)
├── simulators/
│   ├── chemical-lab/                     # Working v1 2D Chemical Lab (acid-base pH, indicators, CO2 fizz, Cu(OH)2 precipitate)
│   ├── aeroponic-tower/                  # Working v1 Aeroponic Tower (mist cycles, EC/pH, PPFD, VPD & crop biomass)
│   └── physics-sandbox/                  # Working v1 2D Physics Lab (Gravity Collisions, Projectile Cannon & Pendulum)
└── pages/
    ├── about.html
    ├── contact.html
    ├── privacy-policy.html
    └── terms.html
```

## Adding a New Simulator

1. Create `/simulators/<your-slug>/index.html` and `/simulators/<your-slug>/<your-slug>.js` using `js/simulator-base.js`.
2. Add one metadata object to `simulators` in `data/simulators.json` (and update `FALLBACK_DATA` in `js/hub.js` if you want `file://` preview fallback).
3. Add the URL to `sitemap.xml`.

## Deployment

- **GitHub Pages:** Push to GitHub and enable Pages from the root `/` of your branch.
- **Cloudflare Pages:** Connect the repo with an empty build command and output directory set to `/` (or `.`).
