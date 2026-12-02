# PDF Keyword Search — landing page

Static single-page site for **PDF Keyword Search**, a Windows desktop app that searches a keyword across every PDF in a folder, scanned files included.

- Live site: https://wqpwzy.github.io/pdf-keyword-search/
- Product (Gumroad): https://wqpwzy.gumroad.com/l/pdf_keyword_search
- 14-second demo: https://youtu.be/gPqzdTrA_b8
- Tutorial: https://dev.to/wqpwzy/how-to-search-text-across-hundreds-of-pdfs-on-windows-including-scanned-ones-2lii

## What the app does

Pick a folder, type a keyword, and get every matching file and page. Text PDFs are searched in seconds. Scanned PDFs are detected, skipped in the fast pass, and OCR'd one file at a time only when you click them. The matching page opens in a side preview with the hit boxed in red.

Windows 10/11, offline after a one-time license check, $19.90 one-time.

## This repo

Hand-written HTML/CSS/JS, no build step. Deployed with GitHub Pages from `main`.

- `index.html` — the page
- `assets/` — screenshots, demo GIF, favicon, share image
- `robots.txt`, `sitemap.xml`
- IndexNow key file at the repo root (used to ping search engines)

## Notes

Screenshots in `assets/` are from a real run on a folder of sample contracts and invoices. No customer data is used.
