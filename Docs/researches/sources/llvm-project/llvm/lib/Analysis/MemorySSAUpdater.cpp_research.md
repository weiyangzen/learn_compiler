# Research: sources/llvm-project/llvm/lib/Analysis/MemorySSAUpdater.cpp

Source group: `group-006258-7b5e93ced722`
Grouped report: `Docs/researches/groups/group-006258-7b5e93ced722_research.md`

## `sources/llvm-project/llvm/lib/Analysis/MemorySSAUpdater.cpp`
- Provides the incremental updater for `MemorySSA` after IR and CFG mutations, instead of rebuilding from scratch.
- Core insertion logic is `getPreviousDef*()` plus `insertUse()`/`insertDef()`: it recursively finds the reaching definition, creates temporary `MemoryPhi`s when cycles appear, simplifies trivial phis, then repairs downstream defs with `fixupDefs()`.
- CFG update support is substantial: `applyUpdates()`, `applyInsertUpdates()`, `removeEdge()`, `removeDuplicatePhiEdgesBetween()`, cloned-loop/block helpers, and exit-block repair all keep phi operands and dominance-consistent defs synchronized with the updated CFG.
- Movement/removal APIs (`moveBefore`, `moveAfter`, `moveToPlace`, `removeMemoryAccess`, `removeBlocks`, `changeToUnreachable`) explicitly reset optimized state and preserve phi correctness through `NonOptPhis` and deferred trivial-phi cleanup.
- Dependencies include `MemorySSA`, `DominatorTree`, IDF calculation, loop RPO traversal, `GraphDiff`, `CFGUpdate`, `ValueToValueMapTy`, and LLVM handle types (`TrackingVH`, `WeakVH`, `AssertingVH`) to survive self-mutating updates.
- Risks/study notes: correctness depends on dominance being current or updated in the right order; duplicate-edge handling is delicate (`EdgeCountMap`); temporary phis are intentionally protected from premature simplification; the easiest path to study is `insertDef()` and then `applyInsertUpdates()`.
