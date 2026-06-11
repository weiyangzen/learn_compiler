# Research: sources/llvm-project/llvm/lib/Analysis/LoopCacheAnalysis.cpp

Source group: `group-006256-4d32e8966c86`
Grouped report: `Docs/researches/groups/group-006256-4d32e8966c86_research.md`

## `sources/llvm-project/llvm/lib/Analysis/LoopCacheAnalysis.cpp`
- Purpose: estimates cache-footprint cost of loop nests by grouping memory references with temporal/spatial reuse and computing per-loop cache-line usage heuristics.
- Important configuration: hidden `default-trip-count` fallback for unknown trip counts and `temporal-reuse-threshold` for reuse grouping sensitivity.
- Important symbols: `IndexedReference` encapsulates a delinearized memory reference; `hasSpacialReuse`, `hasTemporalReuse`, `computeRefCost`, and `delinearize` implement reuse/cost logic. `CacheCost` builds reference groups, computes loop costs, and exposes `getCacheCost`.
- Dependencies: relies on `ScalarEvolution`, `LoopInfo`, `Delinearization`, `DependenceAnalysis`, `AliasAnalysis`, `TargetTransformInfo` cache-line size, and breadth-first traversal of loop nests.
- Integration role: `LoopCachePrinterPass` computes `DependenceInfo` for a loop and prints heuristic cache costs. The analysis only handles single-innermost-loop nests and mostly simple affine/delinearizable array accesses.
- Risks: strongly heuristic. Unknown trip counts use a default; cost model saturates/invalidates when non-constant; one-dimensional fallback is narrow; spatial reuse requires constant last-subscript deltas; temporal reuse depends on precise dependence distances. The FIXME in grouping notes that opposite-direction accesses can be under-costed.
- Study notes: follow `CacheCost::calculateCacheFootprint` first, then `populateReferenceGroups`, then `IndexedReference::computeRefCost`. The design is “group reusable references, then sum representative costs”.
