# Event Horizon: Mandelbrot

Fall into a three-dimensional fractal, for ever. One HTML file, no build step.

**[Play it in your browser](https://user863.github.io/event_horizon/)**

[![A small figure falling into a rainbow-coloured Mandelbulb](media/fall.jpg)](https://user863.github.io/event_horizon/)

## What it does

- **Ten worlds**: Mandelbox, Mandelbulb, Menger sponge, Sierpinski tetrahedron, quaternion Julia set, Apollonian caves, and four more:
  - **Golden Lace** folds space with the fifteen mirrors of an icosahedron and grows by powers of the golden ratio.
  - **Gplot²** crosses two of Hofstadter's butterflies at right angles. They share the energy axis, each has its own magnetic field, and only what lies in the bands of both is solid, so the forbidden gaps become tunnels. The band edges are fitted to computed spectra, and the finer levels are stylised.
  - **Karst** is a landscape of limestone terraces: a sheet that is folded, tipped over by 45 degrees and folded again, for ever.
  - **Nacre** is a hall of touching mother-of-pearl spheres and spirals: the limit set of a Kleinian group, turned inside out.
- **No bottom**: each world is a single structure. Finished iterations are absorbed on the CPU, so the zoom does not run into the limits of floating-point numbers.
- **Fall or explore**: steer and dodge for a score, or fly freely and stop anywhere. The walls are solid: hitting one head-on costs far more shield than a scrape.
- **Your own equations**: click **+ YOUR OWN** and type or paste a formula, LaTeX included. For example:

```
x = x^3 - 3x(y^2 + z^2) + x0
y = -y^3 + 3y x^2 - y z^2 + y0
z = z^3 - 3z x^2 + z y^2 + z0
```

## Keys

| | Fall | Explore |
|---|---|---|
| **WASD** | steer | fly |
| **Mouse** | look | turn |
| **Shift** | boost | fast |
| **Space** | brake | up (**C** down) |
| **Scroll** | | shrink, grow |

**E** switches between the two, **P** pauses. **F** world, **Q** quality, **G** distance, **L** colours, **T** stars, **V** visor (first person), **M** sound.

**Quality** has four steps. XHIGH is experimental: finer detail, longer shadows and more light gathering, up to 4K, aiming for 30 frames a second. It wants a fast graphics card, and looks its best when you stop in Explore and let the picture settle.

## On a phone

- **Fall**: drag anywhere to steer; the further you drag, the harder you turn. Hold **BOOST** or **BRAKE** with the other thumb.
- **Explore**: the left thumb flies, the right thumb turns, two fingers shrink and grow.

## Run it yourself

It needs a browser with WebGL 2 and an internet connection (Three.js comes from a CDN).

```bash
python3 -m http.server 8420
```

Then open http://127.0.0.1:8420/.

## Credits

The shapes are published mathematics: the Mandelbulb is by Daniel White and Paul Nylander, the Mandelbox by Tom Lowe. Gplot² follows the recursion in Douglas Hofstadter's 1976 paper on electrons in a magnetic field; the name is from his book *Gödel, Escher, Bach*. Nacre belongs to the family of Kleinian limit sets drawn by Jos Leys and in the book *Indra's Pearls*. Karst builds on Kali's "Amazing Surf" fold. Golden Lace builds on the Mandelbox and on the well-known trick of folding space with the mirrors of a polyhedron. The cubic, quintic, power-nine and (p, q) examples come from the Wikipedia article [Mandelbulb](https://en.wikipedia.org/wiki/Mandelbulb).

[MIT License](LICENSE). Borrowed shader code is listed in [THIRD_PARTY.md](THIRD_PARTY.md).
