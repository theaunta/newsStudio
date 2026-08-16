# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

**Versial Aunta Khabar Studio** — a bilingual Hindi/English news-card maker, distributed as a single-file PWA. There is no build step, no bundler, no npm. The entire application ships as `index.html` + a service worker (`sw.js`) + manifest + icons.

Open `index.html` directly in a browser (or serve it with any static file server) to run the app.

## Architecture

`index.html` is 2500+ lines and contains **three embedded HTML documents** stitched together:

### 1. Shell (lines 1–133 / 2440–end)
The outer page renders a top navigation bar with two tab buttons (`data-app="khabar"` and `data-app="pro"`). When a tab is activated, a `<script type="text/html" id="src-…">` template is read, injected into a sandboxed `<iframe srcdoc="…">` inside the matching `.pane`, and shown. Each app is lazy-loaded once and then kept alive (hidden/shown via CSS opacity). The shell also handles the PWA install prompt and keyboard shortcuts (1/2 to switch tabs).

### 2. Khabar Studio (lines 134–1739) — `id="src-khabar"`
A bilingual headline card generator targeting Facebook viral posts.

Key data structures:
- `LAYOUTS` — array of named layout configs (photo-fill, split, full-bleed, etc.)
- `THEMES` — accent colour + name pairs
- `GRADES` — colour-grade filter presets (cinematic, BW, warm, etc.)
- `PRESETS` — category tag presets (GROUND REPORT, BREAKING, etc.)
- `state` — single flat object holding all UI values (headline text, fonts, colours, overlays, flags)
- `slots[]` — array of loaded photo objects; `active` is the current index
- `overlays[]` — array of overlay/sticker image objects, each with position, scale, opacity, shape, inner-pan state

Rendering pipeline (`render(scale)`):
1. Optionally upscale to 2× or 3× canvas size (supersampling)
2. `drawPhoto()` — draw background image with pan/zoom, apply CSS filter grade
3. `drawGrain()` — optional film grain via noise pixel-draw
4. Per-layout scrim/gradient pass
5. `drawOverlays(…, 'below')` — overlays that sit beneath text
6. `paintTag()` / `paintHead()` / `paintSub()` — text layers with wrapping, per-word colour, effects (shadow / outline / plate)
7. `drawOverlays(…, 'above')` — overlays above text
8. Brand bar at the bottom
9. Crop guides
10. `sharpenAndDither()` at export time

Drag interaction: a `moveMode` segmented control switches which element is being dragged (photo / headline / sub line / overlay / inside-shape inner pan). Touch and mouse are both handled; pinch-to-zoom is supported for the photo layer.

### 3. News Studio Pro (lines 1740–2440) — `id="src-pro"`
A different card format: caption bar + news ticker ribbon, designed for broadcast-style lower-thirds. Has its own independent state object `S`, canvas (`cvs`), draw loop, font/look config, photo upload, inset image, and export path.

Key data:
- `S` — state object with `img`, `logo`, `W`/`H`, pan/zoom, text fields, shadow config, etc.
- `LOOKS` — theme presets (Dark, Paper, Saffron, Forest, Night, etc.), each specifying bg/fg/accent colours and whether to use a dark background
- Panel tabs: Content / Design / Export, toggled in the right sidebar

### Service Worker (`sw.js`)
Cache name is `khabar-studio-v1`. **Bump the `CACHE` constant whenever you ship a new build** — otherwise phones won't pick up changes. Caches the app shell (cache-first with background refresh) and Google Fonts (cache-first).

## Making changes

Because everything lives in one HTML file:
- Khabar Studio's HTML/CSS/JS is inside `<script type="text/html" id="src-khabar">…</script>` (lines ~134–1739).
- News Studio Pro's HTML/CSS/JS is inside `<script type="text/html" id="src-pro">…</script>` (lines ~1740–2440).
- Shell CSS and JS are in the outer document's `<style>` and `<script>` sections.

### When you add a new canvas feature
- Add it to `render()` / `draw()` in the relevant sub-app.
- If it adds a persistent setting, add a key to `state` (Khabar) or `S` (Pro) with a sensible default.
- Wire any new UI controls inside the `DOMContentLoaded` / init block of that sub-app.

### Deploying
Bump `CACHE` in `sw.js` (e.g. `khabar-studio-v2`) so installed PWAs refresh their cache. Then upload all files (`index.html`, `sw.js`, `manifest.webmanifest`, icons) to the static host.

## Fonts
Both apps load from Google Fonts. Font families used in canvas rendering must be explicitly awaited with `ensureFont(family)` before drawing — the browser needs to have loaded the font before `ctx.fillText` can use it. The `ensureFont` function uses `document.fonts.load(…)`.
