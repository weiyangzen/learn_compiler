# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/LoopRotationUtils.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/LoopRotationUtils.h`
- Purpose: utility entry point for loop rotation, converting loops to bottom-tested form and optionally simplifying latches.
- Important symbols/config: `LoopRotation(...)` with many policy knobs: `RotationOnly`, header-size `Threshold`, `IsUtilMode`, `PrepareForLTO`, `CheckExitCount`.
- Dependencies/integration: requires/uses `LoopInfo`, `TargetTransformInfo`, `AssumptionCache`, `DominatorTree`, `ScalarEvolution`, `MemorySSAUpdater`, and `SimplifyQuery`.
- Risks/study notes: profitability and legality are intertwined in the single API; `IsUtilMode` bypasses profitability heuristics, which is useful for manual utility use but can over-rotate if misapplied.
