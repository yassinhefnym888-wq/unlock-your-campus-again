UNLOCK YOUR CAMPUS — STATIC DEPLOYMENT

This is a plain HTML/CSS/JavaScript site. It does not need npm, React build, or a dist folder.

IMPORTANT: deploy the CONTENTS of this folder, not the ZIP itself and not a parent folder containing this folder.
The deployed root must contain index.html, src/ and assets/ together.

NETLIFY:
- Unzip this archive.
- Drag the extracted folder's contents (or zip the contents so index.html is at the ZIP root) to Netlify Drop.
- For Git deployment, set Publish directory to . and leave Build command empty.

VERCEL:
- Import a Git repository containing index.html, src/, assets/ at repository root.
- Framework Preset: Other
- Build Command: empty
- Output Directory: .
- Install Command: empty
- Root Directory: repository root (the folder where index.html is located)

If you still see 404s, open DevTools > Network, click one failed request and check its exact Request URL. This identifies a missing/mis-rooted file.
