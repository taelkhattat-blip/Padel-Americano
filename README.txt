PADEL AMERICANO PWA
===================

Files:
- index.html: the app
- manifest.webmanifest: installable app settings
- sw.js: offline cache
- icon-192.svg / icon-512.svg: app icon

IMPORTANT:
A PWA must be served from an HTTPS website to be installable and to enable offline caching.
Opening index.html directly from Files on iPhone is not enough.

Easy publishing option:
1. Create a GitHub account and a new public repository named padel-americano.
2. Upload all five app files to the repository root.
3. Open Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch, branch main, folder /(root), then Save.
5. Wait for GitHub Pages to publish the site.
6. Open the published HTTPS address in Safari on iPhone.
7. Tap Share > Add to Home Screen > Add.

The app saves players, rounds and scores in browser local storage on that device.
Scoring convention implemented: winning team gets +4 per player; losing team gets minus its own games (e.g. 4–3 = +4 and -3 per player).
Automatic mode rotates players/partners heuristically; manual mode lets you choose four players per match.
