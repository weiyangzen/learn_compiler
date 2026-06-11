# Research: sources/llvm-project/llvm/lib/Analysis/LoopInfo.cpp

Source group: `group-006256-4d32e8966c86`
Grouped report: `Docs/researches/groups/group-006256-4d32e8966c86_research.md`

## `sources/llvm-project/llvm/lib/Analysis/LoopInfo.cpp`
- Purpose: implementation of natural loop discovery utilities and most `Loop` query/manipulation helpers used throughout LLVM.
- Important symbols: invariance/hoisting helpers (`isLoopInvariant`, `makeLoopInvariant`), induction/bounds helpers (`getCanonicalInductionVariable`, `getInductionVariable`, `LoopBounds`, `getBounds`, `isCanonical`), structural checks (`isLCSSAForm`, `isLoopSimplifyForm`, `isSafeToClone`), metadata helpers (`getLoopID`, `setLoopID`, `addStringLoopAttribute`, `isAnnotatedParallel`), and loop-erasure support via `UnloopUpdater`.
- Dependencies: uses `ScalarEvolution`, `InductionDescriptor`, `LoopNestAnalysis::skipEmptyBlockUntil`, `MemorySSAUpdater`, dominance, metadata/DebugLoc utilities, and generic loop-info infrastructure.
- Integration role: foundational loop API for analyses and transforms. It supports legality queries, metadata preservation/update, loop deletion/reparenting, debug/printing, and the `LoopAnalysis`/legacy `LoopInfoWrapperPass` pass-manager surfaces.
- Risks: many helpers encode structural assumptions such as simplify form, rotated form, unique exit/latch, or valid metadata shape. `makeLoopInvariant` deliberately strips metadata when hoisting because control dependence can invalidate it; callers must preserve/update other analyses like MemorySSA and ScalarEvolution carefully.
- Study notes: the file mixes public loop query API with mutation/maintenance logic. For research, separate it mentally into: invariance/IV reasoning, loop metadata handling, LCSSA/structure predicates, and `LoopInfo::erase`/`UnloopUpdater` CFG maintenance.
