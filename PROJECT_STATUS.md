# FRANKEN XIII — Project Status & Source-of-Truth Registry

**Status date:** 2026-09-22

**Repository:** `D:\Work\XIII\xiii`

**Baseline revision:** `c85b9d1` (`main`); Ego Reborn bug fixes, Boss HP Gate 60/40/20, and ID refactors implemented.

**Unity version:** `6000.5.8f1`

This file is the repository entry point for deciding what is design canon, what is currently implemented, and what has actually been verified. It does not replace the GDD.

## 1. Authority and precedence

When two sources disagree, use this order:

1. **Latest explicit Director decision marked LOCK.** A newer explicit Director decision overrides every document below it.
2. **Battle and Funding Demo master.** `30_BATTLE_DEMO_MASTER_v2.5.0_CURRENT.md` is the current reference for battle and demo scope and overrides conflicting passages in the other pack documents. Only its `DIRECTOR` entries, and `BASELINE` entries that do not conflict with them, are rules. `PROPOSED`, `TEST`, and `OPEN` entries, including the values in `30_COMBAT_DEMO_DATA_v2.5.0`, are not approved rules.
3. **Funding Demo scope and assets.** For the May 2027 demo, use `26_FUNDING_DEMO_STORYBOARD_ASSET_MANIFEST_v2.4.1_CLEAN.md` and `25_FUNDING_DEMO_BLUEPRINT_v2.4.1_CLEAN.md`. The Storyboard & Asset Manifest wins over the shorter Blueprint on timing and scope.
4. **Combat rules and terminology baseline.** `05_COMBAT_SYSTEM_MASTER_v2.3.1_CLEAN.md` is the combat authority; `06_BATTLE_SYSTEM_STANDARD_v2.3.1_CLEAN.md` and `04_TERMINOLOGY_STANDARD_v2.4.1_CLEAN.md` define shared terminology. For other disciplines, follow the authority hierarchy in `01_GDD_STANDARD_PACK_v2.4.1_CLEAN.md`.
5. **Current repository implementation.** Source, scenes, assets, packages, and ProjectSettings describe what exists now. They do not silently redefine a LOCK design rule.
6. **Fresh verification evidence.** A claim such as PASS, playable, or build-ready requires a current reproducible compile, build, automated test, or recorded playtest against the current revision.
7. **Historical handoffs and logs.** Older summaries, logs, backups, and superseded documents are context only.

The GDD Standard Pack currently lives outside this repository at:

`D:\Work\XIII\FRANKEN_XIII_CLEAN_PACK_v2.4.1`

Do not use the directory name alone as the content version. Files in the pack carry their own versions, such as the v2.5.0 battle and demo master. This pack replaces the v1.10.x GDD Standard Pack, which is historical context only.

## 2. Director decision 2026-09-20 — per-actor Beat model — LOCK

This decision supersedes the Funding Demo rule for six shared Action Nodes:

- Every combatant owns a fixed number of Beat slots per round instead of drawing from one shared action queue.
- Each playable Character has exactly **2 Beats** in the Demo.
- Each regular Enemy has exactly **1 Beat**; a Boss has exactly **3 Beats**.
- Resolution uses global Beat barriers: every scheduled action in Beat 1 resolves or cancels before Beat 2 begins, and Beat 2 completes before Beat 3.
- Actions from different actors inside the same Beat belong to the same rhythmic step. The exact effect-resolution policy inside one Beat is still **OPEN**; the current prototype launches those actions concurrently with small presentation offsets, so it must not be described as deterministic priority.
- Deleting an action removes only the latest action belonging to the currently selected actor. It does not remove another actor's action or clear that actor's complete plan.
- Player UI is organized per actor, with that actor's Beat slots shown on the same row.

The resulting Demo maximum is still six player actions when all three Characters fill both Beats, but it is a **3 Characters × 2 Beats allocation**, not a flexible six-node shared budget.

## 3. Funding Demo rules relevant to this repository

Reconciled on 2026-12-29 with `30_BATTLE_DEMO_MASTER_v2.5.0_CURRENT.md`. Labels follow that document: `DIRECTOR` is a decision, `BASELINE` is an inherited rule that does not conflict with one, and `PROPOSED` / `TEST` / `OPEN` are not approved rules.

### 3.1 Current rules

**Scope and round flow**

- `DIRECTOR` The Demo roster is XIII, Lê Mặc, and An. The Demo has two normal combats (bandits, then ghouls) and one boss fight in the underground Lab, with no return to Bãi Tha Ma for the boss.
- `BASELINE` Each playable Character has 2 Beats per Player Phase, which matches section 2. Enemy Intent is committed and shown before Player Planning.
- `BASELINE` Beat slots are chosen manually, an occupied slot can be replaced, and an empty Beat keeps its position.
- `DIRECTOR` There is no action Priority and no Counter. New buffs, debuffs, Shields, Weakpoints, and Daze affect calculations from the next Beat. HP and existing Shield change live, hit by hit.
- `DIRECTOR` A multi-hit source finishes all of its hits before Downed is checked. Sources that have not started then move to another valid target. This settles part of the intra-Beat policy that section 2 lists as OPEN; the exact contact order and tie-break remain `OPEN`.

**Soul**

- `BASELINE` Capacity is **3 Red Soul + up to 6 Blue Soul**. Costs consume Red first, then Blue. Red refills at the start of a Player Phase, one per Standing Active Character. Blue persists across rounds within a battle.
- `DIRECTOR` Soul earned during Execute is usable only from the next Player Phase.
- `BASELINE` Blue Soul rewards: +1 on Break, +1 on Crit (once per actor, battle, and target), +1 on Weakpoint when the hit is not a Crit, +1 on Overkill per enemy, and +2 delayed from a Generate skill. The Weakpoint trigger is `PROPOSED` and the Overkill threshold is `OPEN`.

**Hit, Limit, and Daze**

- `DIRECTOR` Miss and passive Guard exist, with rates tuned later in data. Passive Guard is not a command. A Guard halves damage before Guard Penetration.
- `DIRECTOR` While a Front target stands, single-target melee cannot select the Rear. Ranged and AoE attacks can reach it.
- `DIRECTOR` Every hit that removes HP and is not Guarded reduces Limit by exactly 1. Misses, Guarded hits, and fully absorbed hits reduce it by 0. Damage size, Crit, Weakness, and `Nhập Hồn` do not multiply Limit.
- `DIRECTOR` Break in round R causes Daze and cancels that source's remaining actions in R. In R+1 and R+2 the target acts normally and has no Limit to reduce. Limit returns to full at the start of R+3.

**Signatures, healing, and items**

- `Nhập Hồn` (An): `DIRECTOR` doubles the result of the buffed Attack or Skill and never doubles Break or Limit. `BASELINE` 0 Soul, 0 Beat, two-round cooldown, no stacking.
- `Toàn Thức` (Mặc): `DIRECTOR` **0 Soul, 1 Beat**. It reveals Weakness, Profile, HP, and Limit, and places one Weakpoint that increases damage taken from the first source that deals damage. The bonus (25%) is `TEST`.
- `Bản Ngã Tái Sinh` (XIII): `BASELINE` scripted at 20% Boss HP, 0 Soul, 0 Beat. Refill timing and the finisher are `OPEN`. The current sample refills 3 Red + 6 Blue at the next Player Planning.
- `DIRECTOR` Healing and Shield skills use base + coefficient × stat + bonus, not %MaxHP alone. The old 800 heal and 350/700 Shield values are historical.
- `DIRECTOR` The four Demo items are Potion, Hi-potion, Antidote, and Revive. Their effect values and starting quantities are not final.

**Boss: Bách Mệnh Quan**

- `DIRECTOR` The body has 3 actions per Enemy Phase and each Hộc Tử Thi has 1, for up to 5 while both are active.
- `BASELINE` HP gates sit at 60/40/20%. Overflow handling and transition timing are `PROPOSED`.
- `DIRECTOR` Top-down Stun from a Dazed coffin is kept as a direction. Its duration and propagation are `PROPOSED`.
- `TEST` Destroying a Hộc Tử Thi deals 60 feedback damage to the body, replacing the old 600. While parts are active, the body takes ×0.7 damage (two parts) or ×0.85 (one part).

**Not re-stated in v2.5.0**

- Playable Knowledge changing combat or narrative outcomes, and the `Nhập Hồn` vignette/noise/audio and `Toàn Thức` reticle requirements, come from the v1.10.x contract. They were not checked against the art and narrative documents in the current pack.

### 3.2 Code differences from v2.5.0

Found by reading the code at `49e04a0` on 2026-12-29. Nothing was run and no code was changed. `BM` is [`BattleManager.cs`](Assets/_Project/Scripts/Combat/BattleManager.cs); other files are in `Assets/_Project/Scripts/Combat/Domain` unless a path is given.

**A. Conflicts with a `DIRECTOR` rule**

| ID | Area | Current code | Evidence |
|---|---|---|---|
| A1 | `Toàn Thức` cost | Resolves instantly during Planning and uses 0 Beats instead of 1. | `BM:952-983`, `BM:1006-1048`; `SpecialCommandRules.cs:49-54` |
| A2 | `Toàn Thức` effect | Sets a Weakpoint flag only. There is no reveal of Weakness, Profile, HP, and Limit. The flag is never cleared, so every later source benefits, and it applies immediately. | `BM:1038`; `DamageCalculatorRules.cs:62` |
| A3 | `Nhập Hồn` | Also multiplies Limit damage. It applies to Skills only, not Attacks. | `DamageCalculatorRules.cs:88`; `BM:1619-1625` |
| A4 | Limit damage | Uses Break stats × multipliers, and Weakpoint doubles it. Basic Attacks deal 0. Limit still drops when Shield or coffin protection absorbs all damage. | `DamageCalculatorRules.cs:79-89`; `BM:1740-1742` |
| A5 | Daze and recovery | The first cancelled action clears Daze and refills Limit at once. A Dazed Boss therefore loses one Beat, then acts in the next two. There is no R+1/R+2 recovery. | `BM:2192-2201` |
| A6 | Priority | Player actions in a Beat are sorted by Item/Support, then Attack, then Special. | `BM:1344-1357`, `BM:1372-1385` |
| A7 | Same-Beat effects | Shield, ATK buffs, DEF shred, Blind, Weakpoint, and Daze apply immediately instead of from the next Beat. | `BM:1525`, `BM:1721`, `BM:1746`, `BM:1905`, `BM:2013` |
| A8 | Retargeting | A player action whose target has died is cancelled. Enemy attacks do retarget. | `BM:1395-1400`, `BM:2212-2227` |
| A9 | Miss and Guard | Miss exists only as a flat 50% while Blind. Passive Guard does not exist. | `BM:1602`, `BM:2284` |
| A10 | Front and Rear | Not implemented. Any enemy can be targeted. | `BM:1117-1202`, `BM:2078` |
| A11 | Multi-hit | Not implemented. Skill data has no hit count, and each action applies damage once. | `Assets/_Project/Scripts/Combat/SkillData.cs:35-57`; `BM:1700` |
| A12 | Healing and Shield skills | `Dẫn Hồn Thuật` heals 30% MaxHP and `Hộ Thân Phù` grants a fixed 350 Shield. Neither scales with a stat. | `Assets/_Project/Scripts/Interaction/CharacterInteraction.cs:162-166`; `BM:1900-1914` |
| A13 | Items | The list is Hồi Hoàn Đan, Power Elixir, Hồn Hoàn, and Antidote, 9 each. Hi-potion and Revive are missing. | `BM:154-183` |
| A14 | Top-down Stun | Not implemented. The suppression flag is only ever set to `false`. | `BM:205`, `BM:234`, `BM:1689` |

**B. Conflicts with a `BASELINE` rule**

| ID | Area | Current code | Evidence |
|---|---|---|---|
| B1 | Enemy Intent | Generated after the player's plan has executed, so it cannot be shown before Planning. | `BM:1863-1868` |
| B2 | Beat selection | The Beat is assigned automatically in order, with no manual slot choice or in-place replacement. | `BM:1218-1262` |
| B3 | Weakpoint Blue Soul | The +1 reward is missing. | `CombatRewardRules.cs:7-24` |

**C. Differs from `PROPOSED` or `TEST` content only.** Do not change code to match until approved.

| ID | Area | Current code | Evidence |
|---|---|---|---|
| C1 | Damage formula | Subtracts DEF with a 10% minimum; v2.5.0 proposes `100 / (100 + DEF)`. Daze forces a Crit instead of ×1.5 damage. Normal enemy attacks and Boss AoE use random ranges and bypass the formula, DEF, and Shield. | `DamageCalculatorRules.cs:55-77`; `BM:2296-2313`, `BM:2399-2421` |
| C2 | Coffin protection | Any living coffin blocks **all** body damage in Phase 1, against the sample ×0.7/×0.85. | `BossEncounterRules.cs:98-115` |
| C3 | Feedback damage | A constant of 600 exists but nothing uses it, so destroying a coffin has no effect on the body. | `BossEncounterRules.cs:48` |
| C4 | Phase change | Phase changes as soon as a hit reaches the gate, so one Execute can cross several gates. Phase changes do not disable coffins. | `BM:1702-1715`; `BossEncounterRules.cs:165-183` |
| C5 | `Bản Ngã Tái Sinh` | The player presses a button and the refill is immediate. | `BM:997-1000` |
| C6 | Overkill | Any kill grants +1. The threshold is `OPEN`. | `BM:1767-1775` |
| C7 | Blind | 50% miss chance for 1 turn, against the sample −0.15 Accuracy for 2 rounds. | `BM:1602`, `BM:1721-1722` |
| C8 | Stats, skill kits, and Empty Bottle | Boss HP is 10000 against the sample 1200, skill kits differ from the sample, and every item returns a bottle. | `BossEncounterRules.cs:45`; `Assets/_Project/Scripts/Interaction/CharacterInteraction.cs:135-168`; `BM:1960` |

**D. UI and tests that disagree with the code itself**

| ID | Area | Finding | Evidence |
|---|---|---|---|
| D1 | Special button labels | Both labels say `1 SOUL`, but the actual cost is 0. | `BM:877`, `BM:883`; `SpecialCommandRules.cs:15` |
| D2 | Special tests | Expect a cost of 1 Soul, and expect `Toàn Thức` to use no Beat. | `Assets/_Project/Tests/EditMode/SpecialCommandRulesTests.cs:8-22` |
| D3 | Reward tests | Expect the old +2 on Daze and still treat the third argument as Weakpoint. The code grants +1 and treats it as Overkill. | `Assets/_Project/Tests/EditMode/CombatRewardRulesTests.cs:7-22` |
| D4 | Coffin protection test | Expects 70 damage out of 100. The code returns 0. | `Assets/_Project/Tests/EditMode/BossEncounterRulesTests.cs:42-53` |

**Already consistent with v2.5.0:** 2 Beats per Character; 3 + 1 + 1 enemy actions; Soul caps, Red-first cost, and exact refund; +1 Blue on Break; one Crit reward per actor and target; `Nhập Hồn` at 0 Soul, 0 Beat, and a two-round cooldown; HP clamping at 60/40/20%.

Section 4 predates this review. Where the two disagree about Special costs, Soul rewards, boss phases, or items, use section 3.2.

## 4. Current implementation status

Status terms:

- **VERIFIED:** reproduced on the audited revision.
- **IMPLEMENTED, UNVERIFIED:** source exists, but no fresh automated/runtime acceptance test proves the complete behavior.
- **PARTIAL:** a recognizable subset exists but differs from the locked contract.
- **MISSING:** no current implementation evidence was found.

| Area | Status | Current evidence / gap |
|---|---|---|
| Unity compile | VERIFIED ON CURRENT CHECKPOINT | Unity `6000.5.8f1` imported and compiled the uncommitted Task 3 working tree on 2026-09-21 with 0 C# errors as part of the fresh EditMode test run and Windows player build. |
| Windows player build | VERIFIED ON CURRENT CHECKPOINT | Fresh `StandaloneWindows64` build completed successfully on 2026-09-21. Artifact: `C:\Users\idola\AppData\Local\Temp\FrankenXIII-Task3-InstantSpecials-Build\FrankenXIII.exe`; log: `C:\Users\idola\AppData\Local\Temp\FrankenXIII-Task3-InstantSpecials-Build\build.log`. This verifies buildability, not PlayMode behavior. |
| Startup scene | VERIFIED | `Assets/_Project/Scenes/BattlePlaceholder.unity` is the only enabled build scene. |
| Plan -> Execute loop | IMPLEMENTED, UNVERIFIED | Player actions are grouped by Beat. All actions in the current Beat resolve/cancel before the next Beat begins, then enemy turn runs. Intra-Beat effect ordering remains OPEN; full PlayMode acceptance is pending. |
| Per-actor Beat budgets | IMPLEMENTED, UNVERIFIED | Each Character has 2 Beats, each regular Enemy has 1, and Boss has 3. Six EditMode rule cases verify these budgets, capacity rejection, and latest-selected-actor Beat lookup; runtime interaction acceptance is pending. |
| Dual Soul 3 Red + 6 Blue | IMPLEMENTED, UNVERIFIED | Red-first reservation, exact Red/Blue refund provenance, Blue cap, and immediate reward state are implemented and covered by five EditMode domain tests. PlayMode HUD/interaction acceptance is pending. |
| Seven-layer damage pipeline | PARTIAL | Core formula exists and `Nhập Hồn` now applies x2 damage/Break to An's next resolved offensive skill. Several effects and actor identities remain string-driven, and full numeric pipeline tests are still missing. |
| Break / Daze | IMPLEMENTED, UNVERIFIED | Daze rewards only on the transition, awarding +2; Crit awards +1 and Weakpoint awards +1 only when the hit is not Crit. Seven reward-rule test cases pass; runtime acceptance is pending. |
| Trio active skills | PARTIAL | Three runtime-created skills per character exist. Definitions are hard-coded by character-name checks rather than authored data assets. |
| Instant Specials | PARTIAL | `Nhập Hồn` and `Toàn Thức` execute in Plan Phase, cost 1 Soul Red-first, consume 0 Beats, and use a two-round cooldown. `Nhập Hồn` persists until An resolves a skill and cannot be stacked while charged. `Toàn Thức` charges Soul/cooldown only after a live enemy without an existing Weakpoint is confirmed. XIII's command is 0 Soul/0 Beat; the inclusive `<=20%` unlock, 3 Red + 6 Blue refill, and `egoRebornActivated` state flag exist. Runtime routing still relies on actor/boss display-name substrings, and full PlayMode acceptance is pending. |
| Special presentation / scripted climax | PARTIAL | Runtime battle messages, Special button labels/states, and a text `[WEAKPOINT]` marker exist. The authored Toàn Thức reticle, Nhập Hồn vignette/noise/audio, pre-charged Nhập Hồn before the Boss, impact freeze, XIII cut-in/finisher, Phase 3 transition, and DPS-race effect are missing. A lethal hit can currently skip the `<=20%` unlock because there is no Boss HP gate/phase transition. Keyboard confirmation also bypasses `Button.interactable`; most handlers guard invalid casts, but an already-active XIII Special can still be invoked again. |
| Boss multi-entity phases | MISSING | The scene has one boss and two support enemies, but no phase contract, 600 feedback damage, drawer protection, or top-down stun implementation. |
| Combat consumable contract | PARTIAL | Two demo items are created at runtime; the four locked items and per-item-type round restriction are not implemented. |
| Narrative / exploration / Playable Knowledge | MISSING | No five-area demo flow, dialogue, investigation, puzzle, world-state, or story-to-combat integration. |
| Automated tests | VERIFIED FOR CURRENT EDITMODE DOMAIN SCOPE | Unity Test Runner on `6000.5.8f1` passed 32/32 EditMode cases, fail 0, skip 0, inconclusive 0, against the uncommitted working tree based on `c85b9d1` on 2026-09-21. Artifact: `C:\Users\idola\AppData\Local\Temp\FrankenXIII-Task3-InstantSpecials-Validation\EditMode-results-retry.xml`. This covers Beat, Soul, reward, and Special rules; it is not PlayMode integration acceptance. |
| Visual/runtime acceptance | UNVERIFIED | No recorded full playthrough, Special interaction smoke test, or multi-aspect UI acceptance run is attached to this revision. The text Weakpoint marker must not be reported as the authored reticle VFX. |

## 5. Verified repository facts

- Git branch `main` is based on `c85b9d1`, synchronized with `origin/main`.
- A fresh 2026-09-21 asset metadata scan found 0 missing `.meta`, 0 orphan `.meta`, and 0 duplicate GUID groups across 357 GUID-bearing metadata files.
- The 2026-09-21 player build completed with 0 C# errors and 29 unique compiler/analyzer warnings. The main categories are obsolete Unity object-search APIs, obsolete sprite/editor APIs, and unsupported/missing serialization metadata.
- The current Windows build directory is approximately 234.4 MiB. It is an external temporary artifact, not a versioned release package.
- The Windows artifact includes AI Inference/Sentis runtime resources that may be removable after a package-usage audit.
- Unity-generated mutations to `ProjectSettings/ProjectSettings.asset` and `Assets/Settings/UniversalRenderPipelineGlobalSettings.asset` were excluded from the Task 3 checkpoint; no intentional package, ProjectSettings, or URP settings change is part of this work.

## 6. Task 3 traceability

| Concern | Runtime source | Rule/test evidence |
|---|---|---|
| Special identity, state, cooldown, targeting, Soul charge, Nhập Hồn consumption, XIII unlock/refill | [`BattleManager.cs`](Assets/_Project/Scripts/Combat/BattleManager.cs) | [`SpecialCommandRules.cs`](Assets/_Project/Scripts/Combat/Domain/SpecialCommandRules.cs); [`SpecialCommandRulesTests.cs`](Assets/_Project/Tests/EditMode/SpecialCommandRulesTests.cs) |
| Special menu labels/interactable state, battle messages, text Weakpoint status | [`BattleUIManager.cs`](Assets/_Project/Scripts/Combat/BattleUIManager.cs) | Requires PlayMode/UI acceptance; no integration test currently covers it |
| Toàn Thức click-target filtering | [`CharacterInteraction.cs`](Assets/_Project/Scripts/Interaction/CharacterInteraction.cs) | Requires PlayMode mouse/keyboard acceptance |
| Beat/Soul/reward rules | [`Combat/Domain`](Assets/_Project/Scripts/Combat/Domain) | 6 Beat + 5 Soul + 7 reward EditMode cases |
| Instant Special pure rules | [`SpecialCommandRules.cs`](Assets/_Project/Scripts/Combat/Domain/SpecialCommandRules.cs) | 14 EditMode cases |
| Damage Pipeline rules | [`DamageCalculatorRules.cs`](Assets/_Project/Scripts/Combat/Domain/DamageCalculatorRules.cs) | 6 EditMode cases; combined current suite is 38/38 |

## 7. Rules for future status updates

1. Never write `100% complete`, `production-ready`, `playable`, or `PASS` from code inspection alone.
2. Every automated test count must name the test platform, result artifact, Unity version, Git revision, and execution date.
3. Every implemented mechanic must link to current source and, where applicable, an automated acceptance test.
4. Mark a GDD rule as implemented only when its full contract is present; visual placeholders or similarly named fields are not enough.
5. If code intentionally diverges from a LOCK rule, create a Director decision first. Do not silently update documentation after the fact.
6. Keep `Ban_Giao.md` synchronized with this registry. `Guideline.md` describes the current prototype interaction model and must not override the GDD.

## 8. Current release classification

**Battle-mechanics prototype — buildable, not a verified Funding Demo vertical slice.**

The next production gate is PlayMode evidence for the Instant Special checkpoint, including cancel/no-cost behavior, duplicate-Weakpoint rejection, charged Nhập Hồn persistence, cooldown timing, disabled-button keyboard behavior, and the return to Player Turn after Toàn Thức. That is followed by automated damage-pipeline verification, stable character/skill/item IDs, and the boss multi-entity/HP-gate contract. XIII's authored finisher and presentation must be completed with that boss contract. A full combat smoke test and responsive UI pass remain required before classifying the prototype as a verified combat slice.
