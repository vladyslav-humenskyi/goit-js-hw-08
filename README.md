# goit-js-hw-08

GoIT Fullstack homework #8 for JavaScript: an image gallery built from an array of data, with event delegation and a modal window from the [basicLightbox](https://github.com/electerious/basicLightbox) library.

**Live page:** [https://vladyslav-humenskyi.github.io/goit-js-hw-08/](https://vladyslav-humenskyi.github.io/goit-js-hw-08/)

## How it works

- `js/gallery.js` holds an `images` array of objects with `preview`, `original` and `description`.
- The array is turned into `<li class="gallery-item">` markup with a template string and inserted into `ul.gallery` with a single `innerHTML` assignment.
- Each preview `<img>` stores the large image URL in `data-source`, and its link points to the same URL.
- One click listener on `ul.gallery` (event delegation) cancels the link navigation with `event.preventDefault()` and, if the click landed on a `.gallery-image`, opens the large image in a basicLightbox modal.
- basicLightbox v5.0.4 is loaded from the jsDelivr CDN (script and stylesheet in `index.html`).

## Styles

`css/styles.css` follows the Figma mockup:

- 3 × 3 grid of 360 × 200 cards with 24px gaps, centred at 1128px wide, 24px top padding.
- Images fill their card with `object-fit: cover`.
- On hover or keyboard focus the image scales up to `1.04` with a 250ms transition.

## Run locally

Serve the folder with any static server (for example the VS Code Live Server extension), open `index.html` and click any image.

## Structure

```
index.html
prettierrc.json
css/
  styles.css
js/
  gallery.js
```
