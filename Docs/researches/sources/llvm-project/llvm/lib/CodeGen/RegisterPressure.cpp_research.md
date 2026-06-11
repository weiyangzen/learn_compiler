# Research: sources/llvm-project/llvm/lib/CodeGen/RegisterPressure.cpp

Source group: `group-006301-3222184d5fe9`
Grouped report: `Docs/researches/groups/group-006301-3222184d5fe9_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RegisterPressure.cpp`
Purpose: implementation of dynamic machine-instruction-level register pressure tracking. It computes current/max pressure by pressure set, tracks live-in/live-out sets, and supports speculative upward/downward pressure queries used by scheduling and heuristics.

Important symbols/configuration:
- Set-pressure helpers: `increaseSetPressure` / `decreaseSetPressure`.
- State/result types: `RegisterPressure`, `IntervalPressure`, `RegionPressure`, `PressureDiff`, `PressureDiffs`, `RegPressureDelta`, `LiveRegSet`.
- `RegPressureTracker` is the central engine. Key methods: `init`, `recede`, `advance`, `closeTop/Bottom/Region`, `initLiveThru`, `getUpwardPressureDelta`, `getMaxUpwardPressureDelta`, `getMaxDownwardPressureDelta`, `getUpwardPressure`, `getDownwardPressure`.
- `RegisterOperandsCollector` and `RegisterOperands` extract unique defs/uses/dead-defs, optionally lane-aware.
- Lane-sensitive helpers (`getLiveLanesAt`, `getLastUsedLanes`, `getLiveThroughAt`, `adjustLaneLiveness`) make subregister pressure tracking possible when `TrackLaneMasks` is enabled.

Dependencies:
- Strong reliance on `MachineRegisterInfo`, `TargetRegisterInfo`, `RegisterClassInfo`, and optionally `LiveIntervals`/`SlotIndexes` when `RequireIntervals` is true.
- Uses target pressure-set metadata (`MRI.getPressureSets`, `TRI->getNumRegPressureSets`, set names/weights/limits).

Integration role:
- Feeds scheduler and other heuristics with both exact tracked pressure and cheap speculative deltas.
- Abstracts over two modes: interval-based (`SlotIndex` boundaries) and region/block-iterator-based tracking.
- Bridges raw machine operands to target-defined pressure sets, including register units for physical registers.

Risks:
- Pressure correctness depends on subtle liveness conventions: dead defs, internal reads, subregister masks, last-use detection, and live-through estimation.
- Speculative bump methods intentionally leave tracker state inconsistent until restored; misuse would corrupt later queries.
- There is explicit fallback behavior for missing physical-register live ranges, especially relevant on targets with huge register files.

Study notes:
- Read `RegisterOperands::collect` and `adjustLaneLiveness` before `RegPressureTracker::{recede,advance}`; they explain what the tracker is actually consuming.
- The “fast” API is `PressureDiff`-based upward deltas; the “slow but exact/rechecking” APIs snapshot and recompute pressure.
- Lane-mask tracking materially changes semantics; many helper branches are only understandable if you keep “full-reg vs tracked subranges” separate.
