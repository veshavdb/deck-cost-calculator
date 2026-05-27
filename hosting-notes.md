# Deck Calculator Hosting

This calculator is a static app. It does not need a backend, database, or build step.

## Files to publish

- `index.html`
- `deck-cost-calculator.html`

## Recommended public hosting

1. Netlify Drop
   - Fastest path for a public URL.
   - Upload this folder or a zip of this folder.
   - Good when you want a link today without setting up a code repository.

2. Cloudflare Pages
   - Good long-term home if you want a custom domain and strong global performance.
   - Connect a GitHub repo or upload the static files.
   - No build command is needed.

3. GitHub Pages
   - Best if you want the calculator versioned in a GitHub repository.
   - Put `index.html` at the repository root and enable Pages from the main branch.

## Suggested settings

- Build command: leave blank
- Publish directory: `/` or project root
- Custom domain: optional
