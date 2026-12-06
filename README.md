# Alice-Snov: Машина Снов - Physics of Carriers for Surrealist Game Design

![Game Design](https://img.shields.io/badge/type-GDD%20Layer-blue) ![Physics](https://img.shields.io/badge/focus-Carrier%20Physics-purple) ![Russian](https://img.shields.io/badge/language-Russian%20%2F%20English-red) ![License](https://img.shields.io/badge/license-Creative%20Commons%20BY--SA-green) ![Status](https://img.shields.io/badge/status-Technical%20Specification-yellow)

**Alice-Snov** (Алиса: Машина снов) documents the **Physics of Carriers**—a sophisticated game design layer for a premium, surrealist CAPTCHA game featuring Alice navigating a dreamlike world of techno-wonders. This is **not an MMORPG**; it's a **serious procedural game with a season structure, character progression, and a philosophical core** based on the principle: **50% + 50% = 100%**.

This repository contains the technical game design addendum, schema definitions, and benchmark profiles that define how "carriers" (game entities with dual nature) behave under the game's internal logic.

---

## 🎭 Philosophical Core

### The Central Principle: 50% + 50% = 100%

The core law governing the game world:

> **Each object contains two halves of complete meaning.**
> 
> At any moment, only 50% is visible (reading #1). The other 50% is hidden or dormant.
> When you encounter the same object again (reading #2), the hidden half reveals itself.
> Together: **100% complete understanding**.
>
> **Between two complete readings = 200%** (you hold both meanings simultaneously, achieving transcendence).

This principle applies at every level:
- **Individual objects**: Duality (literal + metaphorical meaning)
- **Game progression**: Each level has two hidden passages/solutions
- **Character arc**: Alice learns from both rational (Quixote) and intuitive (Sancho) perspectives
- **Benchmark scoring**: Both halves must be evaluated for full assessment

### Inspiration: Don Quixote + Surrealism

| Element | Meaning |
|---------|---------|
| **Alice (protagonist)** | The seeker, non-judgmental observer |
| **Don Quixote + Sancho** | Rational (Q) vs. Intuitive (S) mirrors within single character |
| **Surrealist landscape** | Dreamlike, impossible physics; meaning via juxtaposition |
| **Machines & flowers** | Fusion of industrial and natural; binary and organic |
| **Captcha mechanic** | Player proves human consciousness through unique interpretation |

---

## 🎮 Game Overview

### Genre Classification

| Classification | Details |
|---|---|
| **Core Type** | Serious procedural game (not idle, not action-game) |
| **Mechanics** | Environmental puzzle-solving with dual-interpretation layer |
| **Art Style** | Surrealist art + retro-futurist technology |
| **Progression** | Season structure (episode-based, 8-16 episodes per season) |
| **Difficulty** | Adaptive; player calibration through benchmarking |
| **Time Investment** | 2-5 hours per episode; designed for deliberate play |
| **Monetization** | Premium game (not F2P); accessibility expansions optional |

### Not an MMORPG Because:

- **Single-player focus**: Alice's journey is personal and philosophical
- **No PvP**: Competition replaced with collaborative meaning-making
- **Finite content**: Designed episodes with narrative closure
- **Offline capable**: Can be played locally (optional online for leaderboards)
- **Deterministic**: Fairness through reproducible game logic, not RNG-balancing

---

## 🏗️ Architecture: GDD Layers

Alice-Snov's game design is documented in layers, with this repository focusing on the **Physics of Carriers** layer:

### Full GDD Stack (from other repos & this one)

```
Level 5: Narrative & Lore (data70, pro2)
  ↓
Level 4: Character Archetypes (daten22)
  ↓
Level 3: Physics of Carriers ← **THIS REPO**
  ├─ Addendum (GDD_addendum_kashin_carriers.md)
  ├─ Carrier Schema (carrier.yaml)
  └─ Benchmark Profiles (benchmark_profile.yaml)
  ↓
Level 2: Mechanics & Progression (from lorenzo)
  ↓
Level 1: Technical Implementation (game engine)
```

---

## 📋 Core Concepts: Carriers

### What is a Carrier?

A **Carrier** is a game entity that:

1. **Contains duality**: Two states/interpretations (Quixotic + Sancho views)
2. **Has weight**: Physical or metaphorical presence affecting game state
3. **Carries meaning**: Each carrier represents a philosophical concept or lesson
4. **Has zero-state**: Can achieve a neutral/dormant state between readings
5. **Transitions between readings**: Mechanism to toggle between 50% states

### Carrier Properties

```yaml
Carrier:
  name: string                    # "Golden Compass" or "The Mirror Pool"
  reading_1: Reading              # First complete interpretation
  reading_2: Reading              # Second complete interpretation
  zero_state: ZeroState           # Neutral/dormant position
  transition_mechanism: Mechanism  # How to switch between states
  
Reading:
  visual_appearance: string        # What Alice sees
  metaphorical_meaning: string     # What it represents
  interaction_mechanic: Mechanic   # How player uses this reading
  experience_points: int           # XP for discovering this reading
  
ZeroState:
  appearance: string               # Dormant or balanced form
  stability: float                 # 0.0 (unstable) to 1.0 (stable)
  transition_cost: int             # Resource cost to toggle
```

### Example Carrier: "The Library That Remembers"

```yaml
name: "The Library That Remembers"

reading_1_quixotic:               # Rational reading
  appearance: "Infinite shelves of thick, leather-bound books"
  meaning: "Human knowledge, accumulated wisdom, structure"
  interaction: "Solve logic puzzles by selecting correct books"
  
reading_2_sancho:                 # Intuitive reading
  appearance: "Forest of whispering trees with paper leaves"
  meaning: "Living memory, nature's intelligence, flow"
  interaction: "Listen to tree whispers to find the path"
  
zero_state:                        # Balanced state (rare)
  appearance: "Twilight clearing with book-trees, half-shadow"
  stability: 0.75                  # Fairly stable but achieves 100% only briefly
  
transition_mechanism: "Solve one puzzle in Quixotic view, then find the listening spot for Sancho"
```

---

## 📂 Repository Contents

### Primary Files

#### 1. **docs/GDD_addendum_kashin_carriers.md** (Full Technical Specification)

The core document, authored by Kashin, expanding the Game Design Document with:

- **Philosophical foundations**: The 50% + 50% = 100% principle applied to game mechanics
- **Carrier archetypes**: 12 major carrier types and their mechanics
- **Transition systems**: Mechanisms for toggling between readings
- **Progression curves**: How players advance through carrier discoveries
- **Difficulty scaling**: Adaptive systems for maintaining engagement
- **Social mechanics** (optional): Leaderboards showing who finds the deepest meaning
- **Procedural generation**: Rules for creating new carriers within the law
- **Quality assurance**: Testing methodology to ensure both readings are equally satisfying

#### 2. **schema/carrier.yaml** (Data Schema)

YAML schema defining the structure of a Carrier entity:

```yaml
Carrier:
  type: object
  required: [name, reading_1, reading_2, zero_state]
  properties:
    name:
      type: string
      description: "Carrier's name, human-readable"
      
    reading_1:
      $ref: "#/Reading"
      description: "First complete interpretation (Quixotic)"
      
    reading_2:
      $ref: "#/Reading"
      description: "Second complete interpretation (Sancho)"
      
    zero_state:
      $ref: "#/ZeroState"
      description: "Dormant/neutral state between readings"
      
    metadata:
      type: object
      properties:
        created_episode: integer
        difficulty_tier: ["novice", "moderate", "challenging", "profound"]
        archetype: string
        
Reading:
  type: object
  properties:
    visual: string
    metaphorical_meaning: string
    interaction_type: ["puzzle", "exploration", "dialogue", "crafting"]
    xp_reward: integer
    flavor_text: string
    
ZeroState:
  type: object
  properties:
    appearance: string
    stability: number  # 0.0–1.0
    transition_time_ms: integer
```

#### 3. **schema/benchmark_profile.yaml** (Skill Assessment)

Profile for benchmarking player understanding (the CAPTCHA-solving layer):

```yaml
BenchmarkProfile:
  player_id: string
  episode: integer
  
  carrier_assessments:
    - carrier_name: string
      reading_1_understanding: score  # 0–100
      reading_2_understanding: score
      integration_score: score        # Can they hold both meanings?
      unique_interpretation: boolean  # Did they find a novel understanding?
      
  overall_metrics:
    comprehension_index: float       # 0.0–1.0, average of all carriers
    duality_capacity: float          # Can they maintain 200% state?
    philosophical_maturity: level    # novice → sage
    
  captcha_authenticity:
    is_human: boolean               # Verdict: human consciousness confirmed?
    confidence: float               # 0.0–1.0
```

---

## 🎮 Gameplay Flow: Alice's Journey

### Episode Structure

```
Episode 1: "The Garden of Mirrors"
  ├─ Carriers Introduced: 2–3
  ├─ Readings Unlocked: 1 per carrier (Quixotic view)
  ├─ Length: 2–3 hours
  └─ Core Lesson: Perception shapes reality
  
Episode 2: "The Machine That Dreams"
  ├─ Carriers Introduced: 3–4 (new)
  ├─ Readings Unlocked: Sancho view of Episode 1 carriers + Quixotic of new
  ├─ Length: 2.5–3 hours
  ├─ Complexity: Carriers start interacting (cascade effects)
  └─ Core Lesson: Contradiction is not error; it's depth
  
Episode 3–8: Escalating Synthesis
  ├─ Player learns to toggle between readings intentionally
  ├─ Discovers zero-states (rare, requires both readings + extra insight)
  ├─ Meets other characters: Projections of Alice's own dual nature
  └─ Final Episode: Player achieves 200% understanding—transcendence
```

### Core Mechanic: "The Two Readings"

**First Time Encounter (Reading 1 — Quixotic)**:
- Alice approaches object with rational lens
- Sees one complete interpretation (50%)
- Solves one type of puzzle
- Receives XP and story progression

**Second Time Encounter (Reading 2 — Sancho)**:
- Different context (dream shift, time passage)
- Same object, radically different appearance
- Intuitive/organic approach required
- Unlocks alternative story path
- Deepens understanding (now 100%)

**Rare: Zero-State (Transcendence)**:
- Requires mastery of both readings
- Object enters neutral/dormant form
- Player must hold both meanings simultaneously
- Triggers "200% moment" — philosophical revelation
- Unlocks secret content/deeper episodes

---

## 🏆 Benchmark System (CAPTCHA Layer)

### Why This Game is a CAPTCHA

Traditional CAPTCHA: "Are you human? Solve this distorted text."

**Alice-Snov CAPTCHA**: "Are you human? Understand this surrealist paradox."

**Authenticity proof through**:
1. **Unique interpretation**: Each human understands a carrier differently
2. **Duality capacity**: Only conscious beings can hold two contradictions
3. **Philosophical growth**: Deep thinkers score higher than bots
4. **Irreproducibility**: Two humans playing never solve identically

### Scoring System

```
Comprehension Index (0–100):
  = Average(all_carrier_scores) where each score = (reading_1 + reading_2) / 2

Duality Capacity (0–1.0):
  = How well player maintains both readings simultaneously
  = Count(zero_states_discovered) / Count(zero_states_possible)

Philosophical Maturity (level):
  Level 1: Can understand 50% (one reading)
  Level 2: Can understand 100% (both readings)
  Level 3: Can understand 200% (transcendent integration)
  Level 4: Can create new carriers following the law

Authenticity Verdict:
  Is_Human = (Comprehension > 60) AND (Duality > 0.3) AND (Growth over time)
  Confidence = 1.0 - P(bot_could_score_this_high)
```

---

## 🔗 Related Repositories

| Repo | Purpose | Link |
|------|---------|------|
| **data70** | Base GDD, chat exports, narrative foundation | https://github.com/svend4/data70 |
| **pro2** | SURREAL_TECH_MAPS (world design, biomes, locations) | https://github.com/svend4/pro2 |
| **daten22** | 16 character archetypes (Alice's facets) | https://github.com/svend4/daten22 |
| **lorenzo** | Knowledge OS (integrates all systems) | https://github.com/svend4/lorenzo |

**Integration Example**:
```
data70 (base narrative) 
  + daten22 (archetypes) 
  + pro2 (world) 
  + alice-snov (carrier physics) 
  + lorenzo (knowledge unification)
  = Complete game experience
```

---

## 🛠️ Implementation Roadmap

### Phase 1: MVP (Core Mechanics)
- [x] Document 50% + 50% = 100% principle
- [x] Define Carrier schema
- [ ] Build 6 prototype carriers
- [ ] Implement simple toggle between readings
- [ ] Create Episode 1 (The Garden of Mirrors)

### Phase 2: Expansion
- [ ] Add zero-states (transcendence mechanic)
- [ ] Implement benchmark profiling system
- [ ] Create Episodes 2–4
- [ ] Design procedural carrier generation
- [ ] Build web visualization of carrier data

### Phase 3: Full Release
- [ ] Complete 8 episodes (full season)
- [ ] Procedural carrier pipeline
- [ ] Leaderboard system (philosophical depth scoring)
- [ ] Accessibility modes (visual, cognitive, motor)
- [ ] Integration with knowledge graph (lorenzo)

### Phase 4: Expansion Seasons
- [ ] Season 2: "Alice in the Reversing Mirrors"
- [ ] User-generated carriers (modding support)
- [ ] Collaborative meaning-making (optional multiplayer)

---

## 📊 Content Scale

| Element | Count | Notes |
|---------|-------|-------|
| **Episodes** | 8 | One season; each 2–5 hours |
| **Carriers per Episode** | 3–5 | Total ~32 unique carriers |
| **Readings per Carrier** | 2 | Plus rare zero-state |
| **Puzzles** | 60–80 | Variety: logic, observation, intuition |
| **Dialogue nodes** | 200+ | Player conversations with projections |
| **Locations** | 20 | Dream-world biomes and architecture |

---

## 🎨 Artistic Direction

### Visual Style

- **Surrealist painting** (Dalí, Kusama influences)
- **Retro-futurist technology** (1960s-70s aesthetic)
- **Impossible geometry** (Escher-inspired spaces)
- **Paper-cut aesthetics** (Japanese kirie influence)

### Audio Design

- **Ambient soundscapes** (not music; sound as environment)
- **Algorithmic composition** (meanings shift as harmony changes)
- **Silence as mechanic** (quiet moments force reflection)
- **Binaural audio** (stereo panning creates spatial duality)

---

## 🧠 Philosophical Foundation

### Key Questions the Game Explores

1. **Can a single thing have two complete, contradictory meanings?** → Yes; this is depth.
2. **Is understanding limited to 100%, or can consciousness expand?** → 200% is transcendence.
3. **What makes something human, not machine?** → Capacity to hold paradox.
4. **Can play be spiritual?** → Yes; gameplay as meditation.
5. **Is game design closer to music or logic?** → Harmony (both).

### Philosophical Traditions Referenced

- **Daoism**: Yin-Yang duality; balance of opposites
- **Zen Buddhism**: Koans (paradoxical truths)
- **Surrealism**: Dreamlogic over rationality
- **Phenomenology**: Perception constructs meaning
- **Don Quixote (Cervantes)**: Madness vs. sanity are both true

---

## 📚 Documentation Structure

```
alice-snov/
├── README.md                               # This file
├── docs/
│   ├── GDD_addendum_kashin_carriers.md    # Full technical spec (40KB)
│   ├── 01_core_and_zones.md               # Philosophical core
│   ├── 02_deck_benchmark.md               # Benchmark system details
│   ├── TECHNICAL_PARALLELS.md             # Connections to other repos
│   └── [future: implementation guides]
├── schema/
│   ├── carrier.yaml                       # Carrier entity schema
│   └── benchmark_profile.yaml             # Benchmark structure
└── LICENSE                                 # Creative Commons BY-SA
```

---

## 🎓 For Game Designers: Building New Carriers

### Template: Creating a Carrier

```yaml
name: "The [Object]"

reading_1_quixotic:
  appearance: "[Rational visual description]"
  metaphor: "[What it means logically]"
  puzzle: "[Logic puzzle, constraint, objective]"
  
reading_2_sancho:
  appearance: "[Dreamlike visual description]"
  metaphor: "[What it means intuitively]"
  puzzle: "[Intuition/observation puzzle]"
  
zero_state:
  appearance: "[How it looks in balance]"
  transition: "[How to find this state]"
  revelation: "[What player learns]"
  
test_cases:
  - "Can a human understand both readings?"
  - "Are both equally satisfying?"
  - "Does the zero-state feel transcendent?"
```

### Validation Checklist

- [ ] Does it embody 50% + 50% = 100%?
- [ ] Is the Quixotic reading complete *on its own*?
- [ ] Is the Sancho reading complete *on its own*?
- [ ] Are they genuinely contradictory (not just different)?
- [ ] Does integration feel like revelation, not confusion?
- [ ] Can the zero-state be discovered (not forced)?

---

## 📄 License

**Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0)**

- ✅ Use for inspiration, study, or as basis for derivative works
- ✅ Modify and remix (must credit)
- ✅ Publish derivative works (must use same license)
- ❌ Can't claim sole authorship
- ❌ Can't use for commercial products without attribution

**Music & Art**: Dalí paintings, Kashin songs, Kusama installations—these are cited but remain original artists' rights. Game design and mechanics are open.

---

## 🤝 Contributing

This is an evolving specification. Contributions welcome:

- **New carrier ideas?** File as suggestion with both readings
- **Mechanical improvements?** Detail with example
- **Philosophical discussion?** Open issues for deeper exploration
- **Implementation?** Help build the actual game

---

**Last Updated**: December 2024  
**Repository Owner**: svend4  
**Current Status**: GDD + Schema Complete; Implementation in Progress  

*Alice-Snov: Where 50% + 50% = 100%, and understanding is the ultimate game.*
