# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/LoopPeel.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/LoopPeel.h`
- Purpose: loop peeling utilities and heuristics, not a pass.
- Important symbols/config: legality checks `canPeel`, `canPeelLastIteration`; transform `peelLoop`; heuristic helpers `gatherPeelingPreferences` and `computePeelCount`.
- Dependencies/integration: uses `Loop`, `LoopInfo`, `ScalarEvolution`, `DominatorTree`, `AssumptionCache`, `TargetTransformInfo`, `ValueToValueMapTy`.
- Risks/study notes: first-iteration and last-iteration peeling are distinct modes with separate legality; preserving LCSSA is caller-controlled and affects transform cost/cleanup.
