# Interactive Double-Slit Experiment

*A for-fun physics experiment. Rough edges included.*

A browser visualization of the double-slit experiment: light through two slits, building up the interference pattern that makes wave–particle duality so strange. Tweak the parameters and watch the fringes shift.

**[Live demo →](https://switchfire6.github.io/Duality/)**

## Features

- Real-time 3D visualization of wave propagation and interference
- Adjustable parameters: wavelength (380–780 nm), slit width and separation, screen distance, animation speed
- Wave and particle modes. Switch to particle mode to watch the pattern build up statistically, one hit at a time
- Calculated fringe spacing and predicted pattern
- GPU rendering via WebGL shaders

## The physics

Intensity across the screen follows:

```
I(θ) = I₀ · cos²(πd·sinθ / λ) · sinc²(πa·sinθ / λ)
```

where `d` is slit separation, `a` is slit width, `λ` is wavelength, and `θ` is the angle from center. The first factor is the two-slit interference; the second is the single-slit diffraction envelope.

Worth trying:
- Change the wavelength and watch fringe spacing track with color.
- Set one slit width to zero for a single-slit pattern.
- Move the screen near or far to slide between the Fresnel and Fraunhofer regimes.

## Built with

React 19 and TypeScript, Three.js (via @react-three/fiber), custom GLSL shaders for the wave field, and Vite.

## Run it locally

```bash
git clone https://github.com/switchfire6/Duality.git
cd Duality
npm install
npm run dev      # http://localhost:5173
npm run build    # production build into dist/
```

## References

- Young, T. (1804). "The Bakerian Lecture: Experiments and calculations relative to physical optics."
- Feynman, Leighton & Sands (1965). *The Feynman Lectures on Physics*, Vol. 3.
- Born & Wolf (1999). *Principles of Optics*, 7th ed.

## License

MIT. See [LICENSE](LICENSE).
