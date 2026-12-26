<p align="center"><img src="icon.svg" width="72" alt=""></p>
<h1 align="center">Race a mountain bike down a ridge above the sea</h1>
<p align="center">Ridge Run is a first-person downhill race against one rival. It runs in the browser, with nothing to install.</p>
<p align="center">
  <a href="https://github.com/titomitto/ridge-run/actions/workflows/site.yml"><img src="https://github.com/titomitto/ridge-run/actions/workflows/site.yml/badge.svg" alt="Site"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-d3202c" alt="MIT license"></a>
</p>

<p align="center"><a href="https://titomitto.github.io/ridge-run/"><img src="docs/hero.png" alt="Chasing the rider in red along the ridge"></a></p>

## Play

Open **[titomitto.github.io/ridge-run](https://titomitto.github.io/ridge-run/)**. A race takes about three minutes.

| Action | Keyboard | Gamepad |
| --- | --- | --- |
| Pedal, brake | W, S or up, down | RT, LT |
| Steer | A, D or left, right | Left stick |
| Jump | Space | A |
| Back to the trail | R | |
| Pause, sound | Esc, M | |

On a touch screen, use the on-screen buttons. The bike pedals by itself.

The game needs a browser with WebGL 2. If it runs slowly, use the
[lighter version](https://titomitto.github.io/ridge-run/?q=low).

## Run it on your computer

You need [Node.js](https://nodejs.org). There is nothing to install or build.

```sh
git clone https://github.com/titomitto/ridge-run.git
cd ridge-run
npm start    # http://localhost:5190
```

Add `?auto` to the address to watch the game ride itself.

## How it is made

Plain JavaScript and [three.js](https://threejs.org). The land, plants, sky, sea and sound are generated in code.

| File | What it does |
| --- | --- |
| `src/course.js` | The trail, jumps and ground height |
| `src/light.js` | Sun, shadows on the land, cloud shadows and haze |
| `src/sky.js` | Clouds, drawn once at load |
| `src/world.js` | Land, sea, grass, rocks, mist and dust |
| `src/plants.js` | Leaf textures and trees |
| `src/models.js` | The bars, hands and rival |
| `src/post.js` | Motion blur, sun shafts and color |
| `src/main.js` | Input, bike physics, race rules and camera |

## License

The code is [MIT](LICENSE). The rider model, textures and three.js have their own licenses, listed in
[CREDITS.md](CREDITS.md).
