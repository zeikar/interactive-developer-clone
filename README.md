# Interactive Developer Clone

Fifteen creative-coding demos in plain JavaScript, rebuilt by following the YouTube tutorials of Interactive Developer: waves, gradients, physics toys and kinetic typography, drawn on a 2D canvas or with PIXI.js. Every one runs live in the browser.

The ideas, designs and original code are Interactive Developer's. This repository is my study of them, written along with each video. Three of those videos have since been made private.

## Demos

| Demo | What you see | Rendering | Original video |
|---|---|---|---|
| [Moving Wave](https://zeikar.dev/interactive-developer-clone/wave/) | Three translucent waves undulating across the screen. | Canvas 2D | [video](https://youtu.be/LLfhY4eVwDY) |
| [Moving Gradient](https://zeikar.dev/interactive-developer-clone/gradient/) | Soft radial glows drifting and pulsing into a shifting gradient. | Canvas 2D | [video](https://youtu.be/D6EiRSRhsbQ) |
| [Rotating Polygons](https://zeikar.dev/interactive-developer-clone/polygons/) | A wheel of coloured squares you drag to spin. | Canvas 2D | [video](https://youtu.be/urDcoyIc6VQ) |
| [Ball Collisions and Bouncing](https://zeikar.dev/interactive-developer-clone/ball/) | A ball bouncing off the edges and off a 3D-looking block. | Canvas 2D | [video](https://youtu.be/sLCiI6d5vTM) |
| [Pluck Strings](https://zeikar.dev/interactive-developer-clone/strings/) | A bouncing ball plucking the rows of strings it passes. | Canvas 2D | [video](https://youtu.be/dXhAQbE8iBg) |
| [Swing Effect](https://zeikar.dev/interactive-developer-clone/swing/) | Squares that swing and tilt as you drag them. | Canvas 2D | [video](https://youtu.be/XNxkVVK6m80) |
| [Pixel Color Ripple](https://zeikar.dev/interactive-developer-clone/ripple/) | A click turns a Van Gogh painting into rippling dots of its own colours. | Canvas 2D | [video](https://youtu.be/kpF0n39xXVM) (now private) |
| [Sheep](https://zeikar.dev/interactive-developer-clone/sheep/) | Sprite sheep walking over scrolling pink hills. | Canvas 2D | [video](https://youtu.be/hCHL7sydzn0) |
| [Kinetic Typography #1](https://zeikar.dev/interactive-developer-clone/typography-1/) | A gooey particle "B" the mouse pushes apart. | PIXI.js | [video](https://youtu.be/HMQ9fEX28fk) |
| [Kinetic Typography #2](https://zeikar.dev/interactive-developer-clone/typography-2/) | A particle "T" the mouse knocks loose. | PIXI.js | [video](https://youtu.be/pJJQZvS9VNI) |
| [Kinetic Typography #3](https://zeikar.dev/interactive-developer-clone/typography-3/) | A letter made of tiny cycling letters that scatter from the mouse. | Canvas 2D | [video](https://youtu.be/YjSwj65I-zg) |
| [Kinetic Typography #4](https://zeikar.dev/interactive-developer-clone/typography-4/) | A "W" glowing with colourful blobs that grow and fade. | Canvas 2D | [video](https://youtu.be/tTr1JML4dls) |
| [Kinetic Typography #5](https://zeikar.dev/interactive-developer-clone/typography-5/) | A "G" scribbled in the colours of a Van Gogh painting you pick. | Canvas 2D | [video](https://youtu.be/Df4RviUikZ0) |
| [Kinetic Typography #6](https://zeikar.dev/interactive-developer-clone/typography-6/) | An "R" of dangling particle chains swinging under gravity. | PIXI.js | [video](https://youtu.be/TuvKsaG4H18) (now private) |
| [Kinetic Typography #7](https://zeikar.dev/interactive-developer-clone/typography-7/) | An "M" of strings you pluck with the mouse. | Canvas 2D | [video](https://youtu.be/lu9n9-oJ-mA) (now private) |

Each demo also has an issue in this repository with its video link.

## About Interactive Developer

Interactive Developer (Jongmin Kim, 김종민) is an award-winning engineer and designer who went on to join Google as a UX engineer. He builds experimental interactive work and teaches creative coding on YouTube.

- [YouTube](https://www.youtube.com/channel/UCdeWxKJuvtUG2xyN6pOJEvA)
- [Blog](https://blog.cmiscm.com/)
- [Wikipedia (Korean)](<https://ko.wikipedia.org/wiki/%EA%B9%80%EC%A2%85%EB%AF%BC_(%EC%9D%B8%ED%84%B0%EB%9E%99%ED%8B%B0%EB%B8%8C_%EB%94%94%EB%B2%A8%EB%A1%9C%ED%8D%BC)>)

## Running locally

The demos load ES modules, so serve the folder instead of opening the files directly:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000/wave/` (or any other demo folder).
