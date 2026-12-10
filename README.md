# Encrypted proposal site

A password-protected Webprofits proposal, served by GitHub Pages from the `gh-pages` branch (the contents of `public/`).

Every HTML page in `public/` is a StatiCrypt blob that decrypts in the browser when the password goes in. The readable pages live in `public-encrypted/` on the author's machine only: the folder is gitignored and a commit check refuses it. Images that belong to the proposal are folded into the encrypted pages, so `public/` holds no readable content beyond the stylesheet, the fonts and the root redirect.

## Updating

1. Rebuild the proposal in its source folder, then run its `stage_publish.py`. It writes the pages into `public-encrypted/` and the shared assets into `public/`.
2. `make encrypt-changed` (or commit: the commit check encrypts and runs the release guard).
3. Push `main`, then update the served branch: `git subtree split --prefix public -b gh-pages && git push origin gh-pages`.

## Password

One shared password for every page, in `.env` (`ENCRYPT_PASSWORD`, gitignored). It is never committed, printed or written here.

## Guard

`make release-check` refuses any readable HTML in `public/` other than the root redirect, and any file that `release-manifest.json` does not allow.
