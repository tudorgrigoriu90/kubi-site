# kubi-site

The published website of Kubi at **https://kubi.nytta-ai.se**: the browser game (`/play`), the
privacy and terms pages in every language, the invite-link fallback (`/r/<CODE>`) and
`/.well-known/assetlinks.json`.

This repository holds **only built files**. Nothing here is edited by hand:

- The source is in the (private) app repository: `web/` and the Expo web export of `app/`.
- Its `Pages` workflow builds the site after CI passes on `main` and force-pushes it to the
  **`gh-pages`** branch of this repository, using the `SITE_DEPLOY_TOKEN` secret (a fine-grained
  token with Contents read/write on this repository only).
- GitHub Pages serves the `gh-pages` branch with the custom domain `kubi.nytta-ai.se`.

This repository must stay **public**: on the free plan GitHub Pages only serves public
repositories. It contains no source code and no secrets (the Supabase key in the game is the
public publishable key that ships in every app build).

Runbook: `docs/runbooks/private-repo.md` in the app repository.
