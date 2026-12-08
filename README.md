# Drafts

A quiet, private writing app for Substack posts. Light and dark modes, light formatting, a focus mode, and controls that fade while you write.

## Privacy

Your drafts are saved only in the browser on the device you write on (localStorage). The app makes no network requests apart from loading its own files, so nothing you write is sent anywhere, including to GitHub. The code in this repo contains none of your writing.

## Install on your phone

1. Open the site's GitHub Pages address in **Safari** (iPhone) or **Chrome** (Android).
2. iPhone: tap **Share → Add to Home Screen**. Android: tap **⋮ → Install app**.
3. Open Drafts from the icon. It runs full screen and works offline.

## Backups

Open **☰** and choose **Save backup file**. On a phone this opens the share sheet, where you can pick **Save to Files**, iCloud Drive or Notes. To move drafts to another device, or bring them back, use **Restore backup**.

Each device keeps its own drafts, and the home-screen app keeps its drafts apart from Safari's. Back up now and then.

## Updating the app

Edit the files, then raise `VERSION` in `sw.js` (for example `drafts-v2`) so installed copies pick up the change.
