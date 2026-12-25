# Regional Anaesthesia Exam Prep — iPhone web app

## What is included
- Responsive study interface designed for iPhone
- Chapter/topic practice
- Answer feedback and explanations
- Bookmarks and incorrect-answer review
- Mixed practice exam
- Local progress saved in the browser
- Basic offline caching after first successful load

## Important content note
This is a starter app with six newly written sample practice questions based on broad topics found in the uploaded textbook. It does **not** contain every question in the book. The complete textbook question bank is copyrighted; this starter does not reproduce it. The app structure can be expanded with independently written questions and explanations.

## Put it on your iPhone Home Screen
A Progressive Web App must be served from an HTTPS website; opening the HTML file directly is not enough for reliable installation/offline behaviour.

1. Upload the contents of this folder to a static HTTPS host (for example, a private GitHub Pages site or Netlify).
2. Open the resulting HTTPS address in Safari on your iPhone.
3. Tap Share, then **Add to Home Screen**.
4. Launch it from the new Home Screen icon.

## Files
- `index.html` — app interface and study logic
- `questions.js` — editable question data
- `manifest.json` — Home Screen app metadata
- `service-worker.js` — basic offline cache

This is an educational study aid, not clinical guidance. Verify clinical decisions against current professional guidance and local protocols.
