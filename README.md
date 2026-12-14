# Emberfall Tactics — steal 3 enemy moves and you play their whole turn 🎭⚔️

[![make.fun competition](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
[![make.fun rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/vivekanope123/best-turn-based-tactics-game/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
[![make.fun reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/vivekanope123/best-turn-based-tactics-game/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)

**Steal 3 enemy moves and you play their whole turn.** Every enemy telegraphs its next move
as an intent card floating over its head — who it will strike, for how much. Walk a hero
beside it and STEAL that card: the enemy loses its planned attack, the stolen intent joins
your hand to play as a gambit, and a golden **puppet string** ties to that foe. String three
foes and the next enemy phase is a **Puppet Turn** — the strung enemies march and strike
their own allies, played by you, strings and control bars drawn over their heads. Every
third card you play also **echoes** back into your hand. Turn order is not waited for here;
it is pickpocketed. **24 chapters, 16 hero classes, 8 three-phase bosses.**

Built for the [make.fun](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
"Make the best turn-based tactics game" bounty. Plays offline in a desktop browser from static
files — no build step, no network, no assets: every unit, tile, card and puppet string is
painted on canvas and every sound is synthesised with WebAudio.

## The hook: intent cards and puppet strings

- **12 intent types** — Volley 🏹, Hex 🔮, Charge 🐎, Guard 🛡, Dive 🦅, Plunder 💰,
  Phalanx 🔱, Doom ☠ (bosses), Snipe 🎯, Curse 🕯, Stampede 🌊, Bulwark 🏰. Each card
  shows its target and estimated damage.
- **Steal** — stand beside a foe (Thieves steal from 2 tiles) and take its card: it can only
  advance next phase. Hand holds 5 cards. The steal also ties a **puppet string** to that
  foe — the meter in your hand panel counts ●●○ toward the Puppet Turn.
- **🎭 Puppet Turn** — with 3 foes strung, the enemy phase is yours: each strung foe hunts
  and strikes its own nearest ally (bosses included), then the strings snap. Smoke Veils
  and Echo Mirrors tie strings too.
- **Play** — stolen cards are gambits: +6 damage, poison every adjacent foe, refresh-and-charge,
  +6 defence, dive-bomb the toughest foe, plunder 400 gold, heal your line, or Doom — 14
  damage to every foe within 2, Snipe +10, Curse poisons a whole knot of foes, Stampede
  shoves the line, Bulwark walls your whole company. **Echo:** every 3rd card played
  returns to your hand. The Queen of Thieves steals your hand back.

## The campaign

Lead Seraphine's company through **24 chapters** on a painted campaign map, from dawn brigands
through lava deserts, a frozen ford, fog-bound stone saints, a drowned admiral and a
self-canonised Saint of Ashes to the Last Ember.

- **16 hero classes + 10 recruits** (23 unit types total) — Lord, Infantry, Archer, Cavalry,
  Mage, Healer, Flyer, Knight, Thief (Pickpocket), Dancer (Encore refresh), Shaman, Ballista
  (range 2–3), Ranger (range 2–3, Far Sight), Templar (Wardwall), Warlock (Blood Price),
  Corsair (Boarding Rush); XP, growth rolls, **promotion at Lv10** into 16 promoted classes.
- **16 terrains** — plains, roads, forests, hills, mountains, rivers, bridges, villages,
  forts, thrones, **lava** (burns), **ice** (no footing), **desert**, **altars**, **oases**
  (strong heal), **ruins** (deep cover); Dijkstra
  movement, height and cover, flyers ignore ground.
- **8 weathers** — Clear, Rain, Snow (−1 Mov), Emberstorm (burning air), Ashfall (+crit),
  Fog, Moonlight (+10 hit), Gale (+1 Mov, −10 hit) — each changes the maths, shown in the
  battle header.
- **8 bosses, 3 phases each** — Hollow King, Vesskar the Ashen Wyrm, Mother of Cinders, the
  Golem Saint, the First Ember, the Drowned Admiral, the Saint of Ashes, the Last Ember:
  summons, fury and poison auras at 66% / 33% HP.
- **Full tactics core** — weapon triangle, bows shred flyers, magic vs resistance, speed +4
  doubles, crits ×3, poison, forecast window, undo, danger zone, support bonuses, enemy AI
  that pathfinds, scores kills and hunts your Lord.
- **Objectives** — rout, seize, defend N turns vs reinforcements, escape north, boss hunts.
- **Campaign layer** — 4 difficulties (Story → Lunatic), Classic permadeath or Casual retreat,
  recruitment by Talk, War Council shop with **14 items** (ember bombs, smoke veils and echo
  mirrors that steal intents and tie puppet strings, phoenix feathers…), **31 achievements**, a **Codex** screen, an
  endless **Arena**
  with escalating waves, **New Game+**, autosave, synthesised soundtrack (M to mute).
- `?shot=battle|map|boss|codex` poses dense gameplay scenes for screenshots.

## Run it

```sh
node serve.ts          # then open http://localhost:8080
```

Hand in / build the dossier the way the grader does:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Layout

- `game/index.html` — the whole game (engine, intent + puppet system, AI, art, audio) in one file
- `main.ts` — copies `game/` + `screenshots/` to the output and writes `dossier.json`
- `vendor/makefun-game.ts` — the make.fun dossier library, copied from the kit unchanged
- `screenshots/` — real gameplay renders (puppet strings mid-battle, campaign map, Puppet Turn vs the final boss, codex)
- `shots.json` — the screenshot poses

MIT licensed. An original game: its own names, art and sounds.
