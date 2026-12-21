# yukezhaoyz.github.io

My personal website: https://yukezhaoyz.github.io

One plain HTML page (no framework, no build step), hosted free on GitHub Pages.

| File | What it is |
|---|---|
| `index.html` | The whole site: content, styles and a few lines of script |
| `photo.jpg` | Headshot, cropped from my LinkedIn photo |
| `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`, `logo.png` | The tick logo: browser tab, bookmarks, phone home screen, and a 512px copy |
| `og.png` | The 1200×630 preview image LinkedIn and others show when the link is shared |

## Publish it (first time, about 5 minutes)

1. On GitHub, create a **public** repository named exactly `yukezhaoyz.github.io`. Don't add a README.
2. From this folder:

   ```bash
   git init -b main
   git add .
   git commit -m "First version of my personal site"
   git remote add origin https://github.com/yukezhaoyz/yukezhaoyz.github.io.git
   git push -u origin main
   ```

3. In the repo, open **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
4. After a minute or two the site is live at https://yukezhaoyz.github.io. Tick **Enforce HTTPS** on the same page if it isn't already on.

## Update it

Edit `index.html`, then:

```bash
git commit -am "Update the Now section"
git push
```

GitHub republishes within a minute or two. Refresh the **Now** section and its "Updated" date every month or two.

## Optional: your own domain (about US$10–11 a year)

A domain such as `yukezhao.com` reads well on a resume. Buy it at a registrar that charges the registry price with no markup (Cloudflare Registrar, for example), then:

1. Add a file named `CNAME` to this repo containing only the domain, e.g. `yukezhao.com`.
2. In the registrar's DNS settings, point the domain at GitHub Pages (four `A` records for the apex domain, plus a `CNAME` record for `www` pointing to `yukezhaoyz.github.io`), as GitHub's custom-domain guide describes.
3. In **Settings → Pages**, enter the domain and tick **Enforce HTTPS** once the certificate is issued (up to an hour).
4. Change the `canonical`, `og:url` and `og:image` addresses in `index.html` to the new domain.

## Check the LinkedIn preview

After publishing, paste the URL into LinkedIn's Post Inspector (linkedin.com/post-inspector) so LinkedIn fetches the new preview image.
