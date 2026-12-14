# Toni Hintikka — personal site

Astro [Starlight](https://starlight.astro.build/) site for Toni Hintikka’s personal brand.
Static build, hosted on **Cloudflare Workers** (Static Assets).

## Pages

Finnish content lives in `src/content/docs/`. The public site is three pages, listed in the sidebar in `astro.config.mjs`:

| Page | URL | Source |
| --- | --- | --- |
| Etusivu | `/` | `src/content/docs/index.mdx` |
| Lähestymistapa | `/lahestymistapa/` | `src/content/docs/lahestymistapa.md` |
| Yhteystiedot | `/yhteystiedot/` | `src/content/docs/yhteystiedot.md` |

Theme overrides are in `src/styles/custom.css`.

Not a mirror of Ai Lab docs — original brand pages only.

## Local

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

Output: `dist/`. Wrangler publishes that directory as static assets (`wrangler.jsonc` → `assets.directory`).

## Deploy (Cloudflare Workers Builds)

Connect this GitHub repository to the Worker in the [Cloudflare dashboard](https://dash.cloudflare.com/): **Workers & Pages** → the Worker → **Settings** → **Builds** → **Connect**.

Use these commands:

- Build command: `npm run build`
- Deploy command: `wrangler deploy`

A push to the production branch runs the build command, then the deploy command. With preview builds enabled, a push to any other branch runs a preview build, and a pull request gets a preview URL. GitHub pull requests receive a comment with that URL when the Git integration is connected.

The Worker name in the dashboard must match `name` in `wrangler.jsonc` (`www`). Workers Builds stores the Git connection and these commands. This repository does not contain an account ID or API token.

From a machine that is already logged in with Wrangler (`npx wrangler login`):

```bash
npm run build
wrangler deploy
```

Live site: **https://www.tonihintikka.workers.dev**

## Stack

- Astro + Starlight
- Cloudflare Workers Static Assets

## For Omarchy agents

Full publish recipe and Starlight gotchas live in the vault skill **`cloudflare-workers-site`** and wiki pages **cloudflare-workers-static-site** / **toni-hintikka-site**. Do not invent a parallel Pages workflow for this repo.
