# Aurora Tree

A single-file WebGL Christmas tree — **Aurora Starlight · Spatial Gesture Christmas Tree**.

No build step, no dependencies to install: the whole scene lives in one HTML file.

## Run it

Open `index.html` in a modern browser (Chrome, Edge, Safari, Firefox).

Or serve it locally:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Interactions

- Drag on the canvas to orbit / gesture through the scene; the pointer leaves a stardust trail.
- Space toggles between the tree and the heart formation.

Keyboard shortcuts:

- `1` — tree formation
- `2` / `H` — heart formation
- `3` / `S` — scattered star field
- `4` — nebula
- `5` / `V` — vortex
- `6` / `R` — stools formation
- `N` — open the wish-card / greeting-card composer
- `O` — snow globe
- `G` — arctic gust (snow squall)
- `C` — cycle camera lens
- `F` — launch a firework
- `K` — reveal the hidden shader "x-ray" panel
- `Esc` — step back (close panel, return to the tree)

## Greeting cards

Cards composed in the studio hang on the tree. An opened card can be shared: the payload is carried in the page's `#card=` fragment, so the link reproduces the same card for whoever opens it.

## Notes

- Desktop, tablet and mobile are all supported (responsive full-screen canvas).
- Fonts are loaded from a CDN, so an internet connection is required for the intended typography.

## Changelog

- v1 — initial aurora starlight scene (deep-blue night palette).
- v2 — twilight palette, five spatial formations, wish-card studio, snow globe, arctic gust, lens cycling, fireworks, hidden shader x-ray panel.
- v3 — sixth formation (stools), 3D greeting-card composer, unfolded wax-sealed card reader with shareable `#card=` links, and high-resolution framed poster export.

## License

The original HTML was provided by the repository owner for publication here. No license is declared yet — add one if you plan to let others reuse it.
