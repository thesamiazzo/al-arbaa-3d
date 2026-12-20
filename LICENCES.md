# Asset licences — al-arbaa 3D prototype

One line per asset. Everything not listed here is generated in code at runtime.

| Asset | Source | Licence | Date |
|---|---|---|---|
| Character meshes + textures: `Elf_Male`, `Orc_Male` (Characters – Fantasy Races Kit, Standard) | https://quaternius.com/packs/charactersfantasyraces.html (via https://quaternius.itch.io/characters-fantasy-races) | Quaternius Asset License (QAL) v1.0 — free for personal, educational and commercial use, no credit required; may not be resold or redistributed as standalone assets | 2026-12-20 |
| Animation clips: Idle_Loop, Walk_Loop, Jog_Fwd_Loop, Sprint_Loop, Sword_Attack, Hit_Chest, Death01, Punch_Cross, Roll, Spell_Simple_Shoot (Universal Animation Library, UAL1_Standard) | https://quaternius.com/packs/universalanimationlibrary.html (via https://quaternius.itch.io/universal-animation-library) | CC0 1.0 Universal (public domain dedication) | 2026-12-20 |
| three.js r160 (WebGL renderer) | https://threejs.org / npm `three@0.160.0` | MIT | 2026-12-20 |
| Ground, bark, dirt, fern and grass textures | generated procedurally on a canvas in `textures.js` | original work, no third-party rights | 2026-12-20 |
| Sky, fog, light shafts, environment map | generated procedurally in `world.js` | original work, no third-party rights | 2026-12-20 |
| All sound (wind, birds, music, footsteps, strike, hit, growl) | synthesised at runtime with the Web Audio API in `audio.js` | original work, no third-party rights | 2026-12-20 |
| Armour pieces, spear, HUD | built from primitives / CSS in this project | original work, no third-party rights | 2026-12-20 |

Notes
- No Mixamo, no Aura Kingdom or other commercial game art is used anywhere in this build.
- The two Quaternius models were re-exported for size only (base-colour textures downscaled to 512 px, normal and roughness maps dropped). Geometry, rig and UVs are unchanged.
