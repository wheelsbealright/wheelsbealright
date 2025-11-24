
# Wheels Be Alright — static site (Edmonton mobile tire & rim swaps)

Pages:
- `index.html` — Home
- `pricing.html` — Pricing
- `about.html` — About Us
- `style.css` — Shared theme
- `logo.svg` — Flashy corner logo (sun + snowflake + wheel)
- `favicon.svg` — Small wheel icon
- `CNAME` — Custom domain: wheelsbealright.xyz (create if not present)

## Publish on GitHub Pages
1. Create repo `<your-username>.github.io`.
2. Upload files to the repo root.
3. In **Settings → Pages**, set **Deploy from a branch** and source `/ (root)`.
4. Under **Custom domain**, enter `wheelsbealright.xyz` and save.
5. Point DNS: A/AAAA for apex to GitHub Pages IPs; CNAME `www` → `<your-username>.github.io`.
6. Toggle **Enforce HTTPS** after propagation.
