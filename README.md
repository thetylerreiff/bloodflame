# bloodflame

An ASCII fire for the terminal, written in [Blood](https://github.com/anomalyco/blood).

![bloodflame burning in a terminal](preview.gif)

```sh
blood run                               # try it
blood build bloodflame.main -o bloodflame # release binary
```

| Key | Does |
|---|---|
| <kbd>↑</kbd> / <kbd>↓</kbd> | feed the fire more or less |
| <kbd>q</kbd>, <kbd>Esc</kbd>, <kbd>Ctrl-C</kbd> | put it out |

It fills the window and follows it when you resize. A truecolor terminal shows it best.

## How it works

- `fire.blood` is the simulation: a grid of heat that rises a row per step, spreads sideways and
  cools. Drifting noise makes some pockets cool faster, which shapes the tongues. It is pure and
  seeded.
- `paint.blood` maps heat to the ramp `` .:^*xsS#$ ``, with a colour and a dim glow for each glyph.
- `main.blood` runs 24 steps a second and handles the keys.

Built and tested with Blood 0.0.19.
