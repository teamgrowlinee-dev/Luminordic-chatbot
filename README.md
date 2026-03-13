# Luminordic Chatbot

Render-ready chatbot service and embeddable widget for LUMI / Luminordic.

## Local

Run the backend from [`server`](./server):

```bash
npm install
npm start
```

Default local URLs:

- `http://localhost:3001/health`
- `http://localhost:3001/demo`
- `http://localhost:3001/widget/loader.js`

## Product Catalog

The chatbot does not use Shopify or WooCommerce APIs directly. It runs against the committed local catalog in [`server/data/productCatalog.json`](./server/data/productCatalog.json).

If you want to rebuild the catalog from the mirrored website files, keep the `Luminordic-website` repo next to this repo or set `LUMINORDIC_SITE_ROOT` to that path.

Rebuild it with:

```bash
python3 scripts/build_product_catalog.py
```

## Deploy

- The widget/backend is intended for Render.
- This repo is deployable directly with the root [`render.yaml`](./render.yaml).
- Required env vars are listed in [`.env.example`](./.env.example).
- Embed snippet after deploy:

```html
<script src="https://YOUR-RENDER-URL/widget/loader.js" defer></script>
```
