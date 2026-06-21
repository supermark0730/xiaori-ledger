# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## What this repository is

**小日帳本 (Xiaori Ledger)** — a tiny **PWA "shell" / launcher page** for an
expense / reimbursement ledger ("小日驚奇內帳請款匯款系統").

The important thing to understand up front: **the actual ledger application
does not live in this repo.** The real app is a **Google Apps Script web app**
(deployed at a `script.google.com/macros/s/.../exec` URL). This repository only
contains the static, installable wrapper that:

1. Provides a PWA manifest + icons so users can "Add to Home Screen" on iOS/Android.
2. Shows a small branded splash page.
3. Redirects into the Google Apps Script app (with a pinned `authuser` so the
   correct Google account opens it).

So changes here affect **installation, branding, redirect behavior, and the
home-screen experience** — not the ledger's business logic.

## File layout

This is a flat, dependency-free static site. There is no build step, no
`package.json`, no framework.

| File | Purpose |
|------|---------|
| `index.html` | The shell page. Contains all markup, inline CSS, and the redirect logic (inline `<script>`). This is the single source of behavior. |
| `manifest.webmanifest` | PWA manifest: app name, colors (`#1E93B4`), icons, `display: standalone`, `portrait`. |
| `icon.svg` | Master vector icon (teal background, white ledger card, red check badge). Source of truth for the visual design. |
| `icon-180-v2.png` | iOS `apple-touch-icon` (180×180). |
| `icon-192-v2.png` | PWA icon (192×192). |
| `icon-512-v2.png` | PWA icon (512×512), also used as the splash image and the maskable icon. |

There are no other directories, configs, tests, or tooling.

## Key conventions & things to know

- **Language:** UI text and commit messages are in **Traditional Chinese
  (`zh-Hant`)**. Keep new user-facing copy and commit messages in Traditional
  Chinese to match the existing style.
- **Brand color:** `#1E93B4` (teal). Used in `manifest` (`theme_color`,
  `background_color`), the `<meta name="theme-color">`, and the page background.
  Accent color is `#E85D4C` (red check badge in the icon). Keep these in sync
  across `index.html`, `manifest.webmanifest`, and `icon.svg`.
- **The redirect target lives in `index.html`** in the `APP` variable
  (`var APP = '.../exec?authuser=...'`). If the Apps Script deployment URL
  changes, or the pinned company account (`authuser`) changes, this is the one
  place to update. The `authuser` query param pre-selects the Google account so
  users don't have to switch accounts each time (it only works if that account
  is already signed in on the device's Safari/browser).
- **Redirect logic is display-mode aware:**
  - Opened from a **home-screen icon** (standalone / `navigator.standalone`):
    immediately `location.replace(APP)` — avoids in-iframe Google login issues.
  - Opened in a **normal browser tab**: it intentionally **does not auto-redirect**;
    it stays on the shell to prompt "Add to Home Screen", and shows a manual
    "進入小日帳本 ›" button as a fallback.
  - Preserve this two-path behavior when editing; it is deliberate.
- **Icon cache-busting:** icon files use a `-v2` suffix specifically to force
  iOS / CDN to bypass stale cached icons (see commit history). If you replace an
  icon's pixels, **bump the filename suffix** (e.g. `-v3`) and update all
  references in `index.html` and `manifest.webmanifest` together, rather than
  overwriting in place — otherwise old icons may persist on devices.

## Development workflow

There is **no build or install step**. To work on this project:

- **Preview locally:** serve the folder over HTTP (a `file://` open is enough to
  see layout, but PWA/manifest/standalone features need a real origin), e.g.
  `python3 -m http.server` then open `http://localhost:8000/`.
- **Test the standalone path:** the auto-redirect branch only triggers in
  `display-mode: standalone`, which in practice means installing to the home
  screen on a device. In a desktop browser you'll see the "stay on shell" branch.
- **Deployment:** the site is static and served as-is (e.g. GitHub Pages /
  static hosting). There is no CI configured in this repo. Committing/pushing the
  static files is the deploy.

## Git / branching for this task

- Develop on branch **`claude/claude-md-docs-68fwub`**.
- Commit with clear messages (Traditional Chinese preferred, matching history).
- Push with `git push -u origin claude/claude-md-docs-68fwub`.
- Do **not** open a pull request unless explicitly asked.

## When making changes — quick checklist

- [ ] Keep brand colors (`#1E93B4`, `#E85D4C`) consistent across HTML, manifest, and SVG.
- [ ] If changing the app URL or account, edit only the `APP` variable in `index.html`.
- [ ] Preserve the standalone-vs-browser redirect split.
- [ ] If replacing icons, bump the `-vN` filename suffix and update all references.
- [ ] Keep user-facing copy in Traditional Chinese.
- [ ] No dependencies / build tools — keep it a single static page.
