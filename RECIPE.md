# Dusk Glass

The Dusk theme with a see-through terminal over a violet-to-navy glow, in a framed pane with rounded corners.

## What it holds

- `layouts/dusk-glass.json`, API 2: Coral's own arrangement (the sidebar on the left; the top bar over the canvas and the inspector).
- On the root: `"theme": "dusk"`, `"terminal_padding": [14, 12]`, `"terminal_opacity": 0.45`.
- The canvas block has a `pane`: background a 150° gradient from `#3b2a66` to `#12203f`, a 1 pt `hairline` border, a 1 pt `accent` focus line, gap 8, radius 12, and `"lone": true` so a single tab is framed too.
- `themes/dusk.json` beside it.

## Check

The terminal's text sits on the gradient, which shows through at about half strength; the open side has the accent line when the canvas is split.
