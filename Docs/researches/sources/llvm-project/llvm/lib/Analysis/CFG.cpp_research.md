# Research: sources/llvm-project/llvm/lib/Analysis/CFG.cpp

Source group: `group-006250-953ecb832da1`
Grouped report: `Docs/researches/groups/group-006250-953ecb832da1_research.md`

## `sources/llvm-project/llvm/lib/Analysis/CFG.cpp`
- Purpose: shared CFG utilities for backedge detection, critical-edge checks, reachability queries, returnability, and coroutine-specific edge classification.
- Important symbols/config:
  - `DefaultMaxBBsToExplore` CLI option bounds reachability search cost.
  - `FindFunctionBackedges`: iterative DFS with explicit stack and `VisitState`.
  - `isCriticalEdge`: both successor-index and destination-block overloads, with `AllowIdenticalEdges`.
  - `isReachableImpl`: core bounded search used by public reachability APIs; exploits `DominatorTree`, `LoopInfo`, and `CycleInfo` shortcuts.
  - `canReturn`, `basicBlockCanReturn`, `instructionDoesNotReturn`.
  - `isPresplitCoroSuspendExitEdge`: special-case coroutine CFG check.
- Dependencies: `LoopInfo`, `CycleAnalysis`, `DominatorTree`, coroutine intrinsics, CFG successor/predecessor helpers.
- Integration role: low-level helper layer reused by analyses such as capture tracking and any pass needing cheap reachability or loop-edge classification.
- Risks:
  - Reachability is conservative when exploration limit is hit: returns `true`.
  - Loop/cycle shortcuts are disabled or weakened when exclusion sets create “holes”.
  - `canReturn` explicitly does not handle recursion.
- Study notes: `isPotentiallyReachable` has multiple fast paths before falling back to bounded graph walk; understanding those shortcuts explains most behavior.
