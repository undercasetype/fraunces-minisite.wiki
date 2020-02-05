1. Add sticker SVG to `src/img`. Make sure file name numbering remains consecutive.
2. Optimise the SVG with a tool like [svgo](https://github.com/svg/svgo).
3. Add styles to `src/css/sticker-hero.css`:
	- `.sticker-X::before` to point to the new SVG.
	- `.sticker-X` to give a width/height matching the sticker's dimensions.
4. Open `src/js/main.js` and update the `numberOfStickers` value.