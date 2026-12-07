# Race Across Austria

A responsive, English-language browser game for practising travel vocabulary, complete sentences, past simple, grammar correction, reading comprehension, and spoken English. It runs on GitHub Pages and needs no build step or external libraries.

## Play locally

Download and unzip the project, then open `index.html` in a modern browser. Keep `index.html`, `style.css`, and `script.js` together in the same folder.

## Publish on GitHub Pages

1. Sign in to GitHub and create a new **public** repository (for example, `race-across-austria`).
2. Upload `index.html`, `style.css`, and `script.js` from this folder to the repository's root. You can also upload this README.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**. Select **main** and **/(root)**, then click **Save**.
5. Wait for the Pages deployment to finish. GitHub will show the live address in **Settings → Pages**. It normally looks like `https://YOUR-USERNAME.github.io/race-across-austria/`.

## Add the game to a ProgressMe lesson

After the GitHub Pages address is live:

1. Copy the full `https://…github.io/…/` address shown in the repository's **Settings → Pages**.
2. Open the lesson in ProgressMe and add a link or web resource to the lesson content.
3. Paste the address and use a clear label such as **Play Race Across Austria**.
4. Save the lesson and open the link once to confirm it loads.

If the lesson editor offers an embed/iframe block, you can use the same published URL there. Otherwise, a regular clickable link opens the game in a new tab.

## Game notes

- Ten checkpoints move the car along an illustrated Salzburg-to-Vienna route.
- Text, multiple-choice, fill-in, reading, and True/False tasks are checked in the browser.
- Spoken tasks use teacher confirmation because the game does not record or automatically grade speech.
- Hints, score, route progress, finish screen, and restart are included.
- All game assets are local CSS/JavaScript. The optional Google Fonts import has system-font fallbacks; the game still works offline without those fonts.
