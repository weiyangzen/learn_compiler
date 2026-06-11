# Research: sources/llvm-project/llvm/lib/Analysis/TargetTransformInfo.cpp

Source group: `group-006260-6bfb08bc07c6`
Grouped report: `Docs/researches/groups/group-006260-6bfb08bc07c6_research.md`

## `sources/llvm-project/llvm/lib/Analysis/TargetTransformInfo.cpp`
- Purpose: provides the public `TargetTransformInfo` facade, default no-op implementation, utility helpers, hardware-loop candidate logic, and legacy/new-PM plumbing.
- Important symbols: `NoTTIImpl`, `HardwareLoopInfo::{canAnalyze,isHardwareLoopCandidate}`, `IntrinsicCostAttributes`, `TargetTransformInfo` forwarding methods, `TargetIRAnalysis`, `TargetTransformInfoWrapperPass`, and CLI overrides such as `cache-line-size`, `min-page-size`, `predictable-branch-threshold`.
- Dependencies/configuration: depends on `TargetTransformInfoImplBase` implementations supplied by targets, plus `ScalarEvolution`, `LoopInfo`, `DominatorTree`, `TargetLibraryInfo`, and many IR classes.
- Integration role: this is the central optimizer-facing interface for cost modeling, legality queries, vectorization preferences, memory behavior, ABI quirks, and more.
- Risks: most methods assert that target costs are non-negative, so bad target backends fail hard in debug builds. CLI overrides globally replace target-provided values. `HardwareLoopInfo` selection is conservative and sensitive to loop shape/dominance assumptions.
- Study notes: the file mostly forwards to `TTIImpl`; the highest-value local logic is in helper classification utilities (`getOperandInfo`, cast/vector context hints) and hardware-loop exit selection.
