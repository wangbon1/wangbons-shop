# wangbons-shop

Source of the storefront and policies for **[wangbons](https://shop.wangbon.xyz/)** — practical digital templates for freelancers.

## What's here

| File | Purpose |
|---|---|
| `index.html` | Product page for the **Freelancer Invoice & Contract Kit** ($19 one-time). Buy button opens the Creem checkout. |
| `terms.html` | Terms of Service: licence, one-time pricing, refunds, no-professional-advice, liability. |
| `privacy.html` | Privacy Policy: what order data is handled, who it is shared with, your rights. |
| `support.html` | Support / FAQ: missing download link, how to open the templates, refunds, licence. |
| `CNAME` | Custom domain `shop.wangbon.xyz` for GitHub Pages. |

Static HTML + CSS only, no build step, no analytics or tracking scripts.

## Run locally

Open `index.html` in a browser, or: `python -m http.server 8080`.

## Related

- Storefront on Creem: https://www.creem.io/stores/wangbons
- Payments Worker + Waffo integration: https://github.com/wangbon1/wangbons-pay
