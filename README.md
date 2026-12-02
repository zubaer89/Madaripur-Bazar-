# Madaripur Super Shop (starter website)

## Files
- `index.html` — responsive shop website
- `products.json` — product name, category, brand, BDT price and image path
- `assets/products/` — 50 individual WEBP product images cropped from the generated catalog collage

## Run locally
Open with VS Code Live Server, or deploy the folder to GitHub Pages.

## GitHub Pages
1. Create a GitHub repository.
2. Upload `index.html`, `products.json`, and the complete `assets` folder.
3. Repository Settings → Pages → Deploy from branch → `main` / root.
4. Open the published Pages URL.

## Important image note
These 50 WEBP files are individual crops from an AI-generated catalog collage. They are photorealistic-style illustrative images, not verified official manufacturer photos. Some package text/logos in AI-generated imagery may be imperfect. This starter contains 50 products, not 400 yet.

## Order flow
- WhatsApp order number: 01571389569 (international format in code: 8801571389569)
- The provided Google Apps Script endpoint is included as a best-effort POST. Verify the Apps Script deployment permissions and expected column mapping before relying on it. WhatsApp opens as the main order channel.
