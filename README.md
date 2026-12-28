# Harmonograph

A small native desktop app in [Blood](https://github.com/anomalyco/blood): a
two-pendulum drawing machine. Drag the sliders and the damped Lissajous figure
redraws; press **Randomize** for a new combination or **Trace again** to watch
the pen draw it from the start.

![Harmonograph window](docs/screenshot.png)

Open the guided walkthrough: [`docs/walkthrough.html`](docs/walkthrough.html) — a
single-page tour of the code, Blood's value and ownership model, typed
effects, verification, and idiomatic design.

## Run

Requires Blood 0.0.25 or newer, and a desktop host that supports `pkg/ui`
(macOS 15+ on Apple Silicon with Xcode Command Line Tools 16.3+).

```sh
blood test
blood run
```

To build a standalone binary:

```sh
blood build -o harmonograph
./harmonograph
```

The window is 940 x 660 points.

## Controls

| Control | Effect |
|---|---|
| X frequency | Horizontal pendulum frequency, 1 to 6 |
| Y frequency | Vertical pendulum frequency, 1 to 6 |
| Phase | Phase offset of the X pendulum, 0 to 1 pi |
| Damping | How quickly both swings decay, 0 to 0.12 |
| Lattice / Bloom / Coil | Preset parameter sets |
| Randomize | Picks a fresh coprime ratio and values, then traces it |
| Trace again | Replays the drawing of the current curve |

Keyboard: `Space` traces again, `R` randomizes, and `1`, `2`, `3` pick a preset.

The pen follows

```text
x(t) = sin(fx t + p pi) e^(-d t)
y(t) = sin(fy t) e^(-d t)
```

for `t` from `0` to `2 pi`, sampled into 216 line segments. The canvas draws a
blood-red to gold gradient along the path, two slowly rotating guide arcs, and
a dot at the current pen position.

## Layout

| File | Contents |
|---|---|
| `main.blood` | Window layout, canvas painter, controls, update loop, entry point |
| `curve.blood` | Pure parameters, curve math, presets, seeding, model state |
| `curve_tests.blood` | Math, preset, and randomized-range tests |
| `main_tests.blood` | Headless UI tests: clicks, presets, tracing, layout, stroke budget |
| `package.blood` | Package manifest and dependencies (`ui`, `motion`) |

## Tests

```sh
blood check
blood test
blood lint
```

The UI tests run without opening a window through `ui.Scene` and
`ui.Window.headless`. They cover button and segment activation, slider
messages, trace timing and stale ticks, layout bounds, and the 256-stroke
canvas budget.

Headless render of the real window on macOS:

```sh
./harmonograph --headless-render out.png --frames 2
```
