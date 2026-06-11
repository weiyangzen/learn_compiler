# Research: sources/llvm-project/llvm/include/llvm/Analysis/CFG.h

Source group: `group-006157-66d4ecd9bbca`
Grouped report: `Docs/researches/groups/group-006157-66d4ecd9bbca_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/CFG.h`
- Purpose: grab-bag of CFG analysis helpers over `BasicBlock`/`Instruction`, including backedge discovery, critical-edge checks, reachability, irreducibility detection, coroutine-special-case edges, and `canReturn`.
- Important symbols: `FindFunctionBackedges`, `GetSuccessorNumber`, `isCriticalEdge`, three `isPotentiallyReachable*` variants, template `containsIrreducibleCFG`, `isPresplitCoroSuspendExitEdge`, `canReturn`.
- Dependencies/integration: uses `GraphTraits`, `DominatorTree`, `LoopInfo`, `CycleInfo`; these helpers are shared by optimization, legality, instrumentation, and CFG analysis code.
- Risks: reachability routines are conservative by contract and may return true when uncertain; `containsIrreducibleCFG()` assumes valid RPO traversal and up-to-date loop info, so stale analyses can misclassify CFG shape.
- Study notes: `containsIrreducibleCFG()` is the most algorithmic piece here: it flags any visited backedge not justified by loop-header ancestry in `LI`.
