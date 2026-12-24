# Embervale — The Ashen Crown ✦

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/wangyiyao2800090-boop/embervale-ashen-crown/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/wangyiyao2800090-boop/embervale-ashen-crown/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

Entered on [make.fun](https://make.fun) for the open-world bounty
**best-open-world-game-20261224-0000**.

The shrine flames of Embervale have gone out, the gloom-things hunt by night,
and the Ashen Warden — who loved the vale so much he refused to let it
change — waits on the northern shrine. You are the wanderer who might bring
back the dawn.

## The world

One seamless map (5200 × 3800), no loading screens: the village of
Emberfall with its well, lamps and smoking chimneys; the River Ember and its
plank bridge; moonherb meadows; the pinewood with glowing mushrooms; Mirror
Lake with reeds and a fisher; the sunken ruins; snowy peaks; and three
shrines — Pines, Tides and Embers — beneath the Shrine of the Ashen Crown.

- **A living day**: five-minute day/night cycle with dawn and dusk light,
  stars, a moon, fireflies and shooting stars by night, drifting
  cherry-blossom petals and birdsong by day, lamps and windows lighting up
  after dark.
- **Weather**: clear skies, rolling rain (with generated rain audio) and fog.
- **Six villagers** with names, roles and dialogue — Elder Mira, Bram the
  smith, Sana the herbalist, Pip the shard hunter, Old Odo the fisher, Lute
  the bard. Two run shops (sword sharpening, potions, herb trading).
- **A full quest chain**: gather moonherbs → drive off the gloom → earn the
  Ember Sigil → kindle the three shrines (each defended by a gloom wave) →
  face the Ashen Warden, who enrages, casts ember fans and summons wolves.
- **Combat**: sword arcs, dodge rolls with i-frames, auto-aimed ember bolts,
  stamina and mana, XP and levels, gold and potion drops, a village well
  that slowly heals you.
- **Secrets**: 12 dawn shards and 6 treasure chests hidden across the vale,
  achievements, a compass with quest marker, minimap and a full map (M).
- **Sound**: every effect synthesized with WebAudio — swings, hits, coins,
  quest chimes, birdsong, rain. P mutes.
- **Touch**: virtual joystick plus tap buttons on mobile; progress saves to
  localStorage.

## Controls

| Key | Action |
|---|---|
| WASD / arrows | Move (Shift to sprint) |
| E | Talk, gather, open, kindle |
| J / mouse click | Sword swing |
| Space | Dodge roll |
| F | Ember bolt (after the Sigil) |
| Q | Drink potion |
| M | Map |
| H | Help |
| P | Mute |

## Run it

Open `game/index.html` in a desktop browser — it is one self-contained file
with no network requests and no dependencies. Or serve the folder:

```sh
node serve.ts   # then open http://localhost:8080
```

`main.ts` is the make.fun entrypoint: it copies `game/` and `screenshots/`
to the output directory and writes the dossier the judge reads.

## License

MIT — see [LICENSE](LICENSE). Original code, art, names and sounds.
