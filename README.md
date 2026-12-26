# WHO SAID IT?

A colourful, mobile-first PWA prototype for a private friend-group guessing game.

## Stage 1 includes
- Responsive Android-friendly UI
- Email/password Firebase Authentication integration (requires your Firebase config)
- Home, room, game preview and result screens
- Installable PWA manifest and service worker
- Local demo room code and sample game interaction

## Not included yet
Real multiplayer, Firestore rooms, anonymous submissions across devices, secure scoring, friend lists and push notifications. These are later development phases.

## 1. Create the GitHub repository
Create a public repository named `who-said-it`. Upload all files and folders from this project to the repository root (not inside another nested folder).

## 2. Enable GitHub Pages
Repository → Settings → Pages → Build and deployment:
- Source: Deploy from a branch
- Branch: `main`
- Folder: `/(root)`
Save. Wait for the Pages deployment to finish. Your URL will look like:
`https://YOUR-GITHUB-USERNAME.github.io/who-said-it/`

## 3. Configure Firebase Email/Password login
1. Open https://console.firebase.google.com/
2. Create a Firebase project.
3. Add a Web App (</> icon) and copy its Firebase config.
4. In Authentication → Sign-in method, enable Email/Password.
5. In Authentication → Settings → Authorized domains, add `YOUR-GITHUB-USERNAME.github.io`.
6. Edit `js/firebase-config.js` and replace every placeholder with the values from your Firebase web app config.
7. Commit and push the change to GitHub.

Do not put service-account keys or private credentials in frontend files. Firebase web config is intended for client apps; protect data later with strict Firestore Security Rules and App Check.

## 4. Install on Android
1. Open the GitHub Pages URL in Chrome on Android.
2. Tap the browser menu (⋮).
3. Choose **Install app** or **Add to Home screen**.
4. Launch WHO SAID IT from your home screen.

PWA installation requires HTTPS; GitHub Pages provides HTTPS.

## Important
This is Stage 1. The room code is generated locally and does not create a real online room. The join button is a placeholder. Do not advertise multiplayer as live until the Firestore + Cloud Functions phase is implemented and tested.

## Updating the PWA
When changing cached files, update `CACHE_NAME` in `sw.js` (for example, `who-said-it-v2`) so devices fetch the new app shell.
