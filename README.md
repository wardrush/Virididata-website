# virididata.com

Marketing site for **Viridi Data** — a measurement-first environmental intelligence
platform. Deployed at [virididata.com](https://virididata.com).

## Structure

- `index.html` — the entire site. One self-contained file: all CSS and JS are inline.
  The only external request is the Google Fonts stylesheet (Spectral, IBM Plex Sans,
  IBM Plex Mono).
- `assets/logo/` — source SVGs for the "Readout" mark. The site inlines its own copies,
  so these are the reference files for other surfaces, not runtime dependencies.

## Deploying

There is no build step. Serve `index.html` from any static host — GitHub Pages, Netlify,
S3, or similar. It also works opened directly from disk.

## Notes for editing

- **Color** is driven entirely by CSS custom properties on `:root`. The full light
  palette is defined there; dark mode redefines only those same tokens, under both
  `@media (prefers-color-scheme: dark)` (guarded so an explicit light choice wins) and
  `:root[data-theme="dark"]`. Never hard-code a color that only works in one theme.
- **The strata motif** (five bands in soil-profile order: Sprout, Field, Forest, Wheat,
  Clay) is the visual signature. Its colors come from the `--st-*` tokens and the logo's
  from `--band-*`; both swap to the reversed set on dark grounds via the `.deep` class.
- The theme toggle is three-state: it follows the system until the visitor picks a side.
- Scroll reveals are progressive enhancement, gated behind a `.js` class — the page is
  fully readable with JavaScript disabled.
