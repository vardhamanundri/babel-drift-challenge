# Babel Drift — Solution Writeup

**Category:** OSINT (Hard)  
**Flag:** `Codephoria(coburg_sv_bosporus_sportplatz)`

---

## 1. Audio Transcription (`echoes.mp3`)

Listening to `echoes.mp3` yields 12 three-word what3words addresses arranged in four stanzas of three:

**Stanza 1**
1. `silver.ripples.flow` (`19.085976, -98.934385` — State of Mexico, Mexico)
2. `grower.slows.atomic` (`50.754326, 6.020833` — Vaalserberg tripoint)
3. `grandest.bright.drums` (`12.976296, 77.592892` — Bengaluru, India)

**Stanza 2**
4. `calm.tides.pull` (`32.814158, -96.84897` — Dallas, Texas, USA)
5. `fragility.harvests.foresee` (`31.497372, 35.486517` — Dead Sea)
6. `notice.coins.glides` (`50.754568, 6.020791` — Vaalserberg tripoint)

**Stanza 3**
7. `reapplying.admiring.ditching` (`24.500013, 12.000015` — Ghat District, Libya)
8. `slippers.lunged.filed` (`50.75446, 6.021047` — Vaalserberg tripoint)
9. `mitigation.plated.mystic` (`41.149997, -112.480008` — Great Salt Lake, Utah, USA)

**Stanza 4**
10. `informal.differ.outlawing` (`12.979611, 77.590707` — Bengaluru, India)
11. `helps.essays.serious` (`27.175089, 78.04247` — Agra, India)
12. `tidies.disliked.environment` (`42.720825, 59.41562` — Karakalpakstan, Uzbekistan)

---

## 2. Tripoint Cluster (Vaalserberg)

Three squares cluster within ~30 meters of each other at the **Vaalserberg tripoint** (*Drielandenpunt* / *Dreiländereck*), where **Belgium, the Netherlands, and Germany** meet:

- `grower.slows.atomic` (`50.754326, 6.020833`) → **Belgium**
- `notice.coins.glides` (`50.754568, 6.020791`) → **Netherlands**
- `slippers.lunged.filed` (`50.75446, 6.021047`) → **Germany**

---

## 3. Native-Language what3words & Literal Translation

Switching `slippers.lunged.filed` (inside **Germany**) to German (`Deutsch`) on `what3words.com` gives:

- `spielende.ziel.feiertag`

Translating literally word for word into English:

- `spielende` → `playing`
- `ziel` → `goal`
- `feiertag` → `holiday`
- **`playing.goal.holiday`**

---

## 4. Final Pin & Flag

Looking up `playing.goal.holiday` (`50.271979, 10.976067`) lands in **Germany** on a football pitch:

- **City:** `Coburg`
- **Pitch:** `SV-Bosporus-Sportplatz`

Formatting as `Codephoria(city_full_pitch_name)` (all lowercase, spaces and hyphens replaced with `_`):

```text
Codephoria(coburg_sv_bosporus_sportplatz)
```
