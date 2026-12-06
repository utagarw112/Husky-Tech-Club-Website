# WHS Husky Tech Website

The public website for WHS Husky Tech, a Hack Club chapter.

## Run locally

This is a plain HTML, CSS, and JavaScript site—no build step is required. From the repository root, serve the site with any static-file server, for example:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Project structure

```
.
├── index.html              # Website landing page
├── *.html                  # Other public pages, including 404.html
└── assets/
    ├── css/                # Shared styles
    ├── js/                 # Shared behavior and meeting data
    ├── images/             # Deployed brand artwork and stickers
    └── source/             # Original reference artwork and documents
```

## Updating the site

- Edit upcoming meetings in `assets/js/meetings-data.js`.
- Put web-ready photos in `assets/images/` and set the matching relative `data-src` and `data-alt` values in the page HTML (for example, `assets/images/photos/hero.jpg`).
- Keep links relative so the site works locally, on GitHub Pages, and on other static hosts.

## Deploy on Hostinger

This is a static website, so it does not need Node.js, a database, or a build command. Upload the repository contents to Hostinger's `public_html` directory.

1. In Hostinger hPanel, add `huskytechclub.site` to your hosting plan and choose a PHP/HTML or blank website option—not the drag-and-drop Website Builder.
2. Open **Websites → Manage → File Manager → public_html**.
3. Upload the contents of this repository, including `index.html`, every other `.html` page, and the entire `assets/` folder. Do not upload an extra outer project folder, or the homepage will not be at the domain root.
4. In **Domains → DNS / Nameservers**, follow Hostinger's connection instructions. If Hostinger asks for nameservers, use the nameservers shown in your account; shared hosting commonly uses `ns1.dns-parking.com` and `ns2.dns-parking.com`. If using DNS records instead, point the root (`@`) A record to the hosting IP shown in hPanel and point `www` to the value Hostinger provides.
5. In **Security → SSL**, activate the free SSL certificate for the domain. Wait for DNS and SSL propagation, then test both `https://huskytechclub.site` and `https://www.huskytechclub.site`.

DNS changes can take several hours, and occasionally up to 24–48 hours, to appear everywhere. Hostinger's [File Manager guide](https://www.hostinger.com/support/4548688-basic-actions-in-the-file-manager-in-hostinger/), [DNS Zone Editor guide](https://www.hostinger.com/support/how-to-use-hostingers-dns-zone-editor/), and [A-record guide](https://www.hostinger.com/support/4468886-how-to-manage-a-records-at-hostinger/) show the current dashboard locations.

There is no `CNAME` file to add: that file is for GitHub Pages, while Hostinger serves the files from `public_html`. For future updates, upload the changed files again (or connect the repository through Hostinger's Git deployment feature if your hosting plan offers it).

## Deploy with GitHub Pages (legacy)

1. Create a GitHub repository and push this folder's `main` branch.
2. In the repository, open **Settings → Pages**.
3. Set the source to **Deploy from a branch**, choose `main`, and select `/(root)`.
4. Save; GitHub publishes the site and serves `404.html` for missing pages.

`.nojekyll` prevents GitHub Pages from applying Jekyll processing. All internal URLs are relative to the repository root, so the site works from a static server without machine-specific paths.
