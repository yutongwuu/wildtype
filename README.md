# Wildtype — Yutong Wu

Static site, same content as the PDF. No build step.

## Publish on GitHub Pages
1. Create a repository and upload **the contents of this folder** (index.html must sit at the repository root).
2. Repository **Settings → Pages → Build and deployment → Deploy from a branch**, branch `main`, folder `/ (root)`.
3. The site appears at `https://<username>.github.io/<repository>/` after a minute or two.

## Before publishing
- A GitHub Pages site on a free account is public: anyone with the URL can open it, and the repository must be public too.
  The pages carry "For MIT admissions review only" and a `noindex` tag, but neither restricts access.
- `robots.txt` only takes effect when the site is served from the root of a domain (a `<username>.github.io` repository or a custom domain).

## Files
- `index.html` — the page
- `assets/style.css` — styles
- `images/` — photographs and figures, named by project number
- `fonts/` — TeX Gyre Heros (GUST Font License), used as the Helvetica-style face
