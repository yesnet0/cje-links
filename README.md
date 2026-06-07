# cje-links

A self-hosted link-in-bio page for Casey Ellis — a replacement for `linktr.ee/caseyjohnellis`.

Single static `index.html` (embedded CSS + vanilla JS, all SVG icons inline, no build
step). Dark/light theme toggle with `localStorage` persistence.

**Live:** https://yesnet0.github.io/cje-links/

## Edit

- **Links / handles:** edit the `<a>` elements in `index.html` (Connect, Read & subscribe, Get in touch sections).
- **Bio / tagline:** the `<p>` inside `.hero` in `index.html`.
- **Avatar:** replace `assets/avatar.jpeg`.
- **Brand color:** `--accent` / `--accent-hover` CSS variables (set in both `:root` and `[data-theme="light"]`).

## Local preview

```sh
bunx serve .
# or: python3 -m http.server
```

## Deploy

Pushing to `main` auto-publishes via GitHub Pages (Pages source: `main` / root). No build.
