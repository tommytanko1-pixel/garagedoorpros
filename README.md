# Garage Door Pros

Garage Door Pros by The Relentless Builder - free homeowner connection service for garage door installation, replacement and repair.

**Live site:** https://garagedoorpros.pages.dev (Cloudflare Pages)

## About deploys

- The production site deploys on Cloudflare Pages at the URL above. This repository mirrors the site source.
- GitHub Pages is not enabled on this repository. GitHub requires the account owner to turn Pages on in repository settings; a workflow's built-in token is not allowed to enable it, which is why the previous `pages-deploy.yml` failed on every push ("Resource not accessible by integration" at the Configure Pages step).
- This repository now runs a verification workflow instead: every push (plus a daily check at 7:30am CT) confirms the live site returns HTTP 200. A red run means the live site is down.
