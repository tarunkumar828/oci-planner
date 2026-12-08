# OCI Planner — install on iPhone

This package is a static Progressive Web App. No build tools, server database, account login or API keys are needed. The public website contains generic application guidance, not your child’s name or birth date.

## Publish on GitHub Pages (from a computer)
1. Unzip the archive. At https://github.com/new create a public repository called `oci-planner` (free GitHub Pages requires a public repository). Do not add personal documents or backup files.
2. In the repository, choose Add file → Upload files (or uploading an existing file for an empty repository). Upload the **contents** of the extracted OCI_Planner_iPhone folder, not the ZIP or the enclosing folder. Ensure `index.html`, `manifest.webmanifest`, `sw.js`, and all three PNG icons are at repository root. `.nojekyll` is optional for this simple static site; include it if visible.
3. Commit the files to `main`.
4. Settings → Pages → Build and deployment → Source: Deploy from a branch → main → / (root) → Save. Use the HTTPS website link shown once the deployment succeeds (typically `https://YOUR-USERNAME.github.io/oci-planner/`).
5. Official docs: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Install on iPhone
1. Open the published HTTPS link in Safari.
2. Tap Share (or More → Share), then Add to Home Screen. Enable Open as Web App if offered, then tap Add.
3. Open the new OCI Planner icon. Wait for “Offline ready” in the dashboard. Use this app consistently; Safari and the Home Screen app may have separate storage.
4. Check a task, type a note, close and reopen the app. Verify both persist. Then try Airplane Mode and reopen the app; the planner should load, but official websites require internet.
5. Apple guide: https://support.apple.com/guide/iphone/bookmark-a-website-iph42ab2f3a7/ios

## Backups and privacy
Progress, completion dates and notes are saved in localStorage on the device. No data is uploaded by the planner. Browser storage is not encrypted by the app, can be cleared or evicted, and is not a cross-device synchronization service. Avoid entering passport numbers, payment details or other sensitive data. Export backups frequently.
Use Share / Save backup to Files and select Save to Files → iCloud Drive, or use Export progress & notes. To restore or move between devices, use Import backup and select the JSON file. Import replaces existing progress after confirmation. Old planner JSON backups can also be imported; previous completion dates may be absent. Do not commit backups to GitHub. Use one installed app instance for editing.

## Local development
Run `python3 -m http.server 8000` from this directory and open http://localhost:8000 on your computer. Direct file previews are not a reliable install or offline test. The service worker requires HTTPS or localhost.

## Application guidance
The existing planner content and references dated December 8, 2026 are retained, with identifying details removed. Reconfirm the current official checklist, postal eligibility and infant attendance requirements before submitting. This package is not an official government application.
