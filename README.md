# V. Samba Shiva Reddy – Portfolio

Static site: `index.html` + `assets/`. No build step.

```
index.html
assets/
  V_Samba_Shiva_Reddy_Resume.pdf   <- resume (replace to update)
  og-image.png                     <- social preview image
  screenshots/                     <- 15 project screenshots
```

## Edit content
Everything (links, skills, projects, achievements) is in the `CONFIG` object near the bottom of `index.html`.

## Resume
Replace `assets/V_Samba_Shiva_Reddy_Resume.pdf` with a new PDF of the same name. Nothing else to change.

## Screenshots
15 original screenshots are in `assets/screenshots/` and listed per project in `CONFIG` (`shots:[{src,alt,cap}]`). To add or replace one, put the image in that folder and edit that project's `shots` list. Visitors can click any screenshot for a larger preview.

## Run locally
Open `index.html` in a browser, or from this folder run `python3 -m http.server 8000` and visit http://localhost:8000

## Deploy (GitHub Pages)
1. Create a public repo named `vsambashivareddy2038.github.io`.
2. Upload `index.html` and the `assets` folder (keep the folder structure).
3. Settings -> Pages -> Deploy from a branch -> `main` / root. Live in 1-2 minutes.
4. After deploying, change `og:image` and `twitter:image` in `<head>` to the full URL, e.g. `https://vsambashivareddy2038.github.io/assets/og-image.png`, so link previews work.
Alternative: drag the whole folder onto https://app.netlify.com/drop

## Contact form
It opens a Gmail/Outlook draft; it does not send messages itself.

## Checklist
Checked by automated test (headless Chromium, desktop 1280px and mobile 390px):
- [x] No JavaScript errors; no horizontal scroll
- [x] Project details open, close by button, Escape and outside click; focus returns to the project button
- [x] Skill tabs work by click and arrow keys, with ARIA states
- [x] Mobile menu opens and closes (button, link click, Escape)
- [x] Form validation and honest "draft ready, nothing sent" message
- [x] Resume links point to assets/V_Samba_Shiva_Reddy_Resume.pdf
- [x] All repo, live-demo, LinkedIn and email values match your brief exactly
To confirm after deploying (could not be tested offline):
- [ ] Open each GitHub and Live Demo link and the Gmail, Outlook and LinkedIn buttons
- [ ] Download the resume and open the PDF
- [ ] Check Google Fonts load and the layout on your phone
