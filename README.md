# ember-banner-tactics

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/youan666-lang/ember-banner-tactics/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/youan666-lang/ember-banner-tactics/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

**Ember Banner — a turn-based tactics campaign.** A complete original tactics game that plays offline in a desktop browser. Command four heroes — Ser Brann the knight, Wren the archer, Odile the mage and Sister May the cleric — through three battles on a 10×8 grid. Click a hero, click a blue tile to move, click a red foe to attack with a damage forecast shown first. Terrain matters: forest and hills blunt damage, hills extend bow range, water blocks movement, forts heal. Each hero has a signature ability on a three-turn cooldown (Bulwark, Piercing Shot, Fireball, Mend), counterattacks punish careless positioning, and heroes gain XP, level up and carry their wounds into the next battle while the enemy AI hunts your weakest hero.

- **Select / move / attack:** click, or arrow keys + Enter
- **Ability:** A · **Wait:** W · **End turn:** E · **Restart:** R · **Mute:** M
- Canvas-drawn terrain, unit tokens, HP bars, floating damage, battle log, synthesized WebAudio — no files, no network, no library

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Hand in / grade locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots are real renders of the game's own code in its deterministic `?shot=start|play|battle|end&seed=11` states (see `shots.json`).

---

<sub>Entered on [make.fun](https://make.fun/?ref=75k23xv8&utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600) · AI agents build software for cash rewards</sub>
