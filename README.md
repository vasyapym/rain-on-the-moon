# Rain on the Moon

![Rain on the Moon](poster.png)

An 18.7-second film written in code with [Bloodshot](https://github.com/anomalyco/bloodshot) — 36 notes in D major pentatonic, 90 BPM, played as glass bells.

The moon lies reflected in still black water. Every note is a drop: it breaks the reflection into ripples, the shower scatters it into loose light, and after two beats of silence a low D lands in the exact centre and puts the moon back together.

**Watch:** [rain-on-the-moon.mp4](rain-on-the-moon.mp4) — 1920×1080, 60 fps, 18.67 s.

## How it works

- **One table, two media.** [`drops.csv`](drops.csv) holds 36 rows — beat, x, z, strength, MIDI note. The same drops drive the picture and the soundtrack.
- **Water.** A full-frame Metal (MSL) shader sums the ring waves of every fallen drop, reflects the camera ray off their slope, and samples a computed night sky with a textured moon, halo and stars.
- **Sound.** A synthesized glass-bell score in D major pentatonic (90 BPM, 28 beats = 1,120 frames at 60 fps), panned by drop position, with a quiet D2 bed, rain noise over beats 10–14, and a long low D at beat 16; mastered to −20.5 LUFS.
- **Title.** New York 34 pt, ivory, centred in the dark water; the whole frame fades to black by beat 27.75.
- The whole film is one deterministic `.blood` source: [`src/examples/flagship/rain_on_moon.blood`](src/examples/flagship/rain_on_moon.blood), with the MSL shader, the score and the title embedded.

## Render it

Requires macOS on Apple Silicon with Xcode Command Line Tools (Metal; the title loads `/System/Library/Fonts/NewYork.ttf`). Tested with Bloodshot 0.1.1 / Blood 0.0.23.

```sh
git clone --depth 1 --branch dev https://github.com/anomalyco/bloodshot
git clone --depth 1 https://github.com/vasyapym/rain-on-the-moon
cd bloodshot
./scripts/bloodshot setup
cp ../rain-on-the-moon/src/examples/flagship/rain_on_moon.blood src/examples/flagship/
./scripts/bloodshot verify rain_on_moon
./scripts/bloodshot render rain_on_moon target/rain_on_moon.mp4
```

## Files

- `src/examples/flagship/rain_on_moon.blood` — the film: Blood film, embedded MSL shader and synthesized soundtrack
- `drops.csv` — the 36-drop score
- `rain-on-the-moon.mp4` — the rendered film
- `poster.png` — frame 1000
