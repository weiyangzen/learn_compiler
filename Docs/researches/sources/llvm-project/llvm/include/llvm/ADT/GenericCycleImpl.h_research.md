# Research: sources/llvm-project/llvm/include/llvm/ADT/GenericCycleImpl.h

Source group: `group-006152-bd503d49b334`
Grouped report: `Docs/researches/groups/group-006152-bd503d49b334_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/GenericCycleImpl.h`
- Purpose: out-of-line template implementation for `GenericCycle`/`GenericCycleInfo`; computes cycle forests over CFGs, including irreducible cycles, without forcing heavy template code into all includers.
- Important symbols: `GenericCycle::contains`, `getExitBlocks`, `getExitingBlocks`, `getCyclePreheader`, `getCyclePredecessor`, `verifyCycle`, `verifyCycleNest`; `GenericCycleInfoCompute` drives DFS numbering and cycle discovery; `GenericCycleInfo::compute`, `splitCriticalEdge`, `getSmallestCommonCycle`, `verify`, `print`.
- Dependencies: relies on `GraphTraits` numbering/epoch APIs, CFG traversal helpers (`successors`, `predecessors`, `depth_first`), `SetVector`-backed block storage from the header, and debug facilities. Comments explicitly scope intended specializations to LLVM IR and Machine IR implementations.
- Integration role: this is the algorithmic core behind cycle analyses used by higher-level passes; it builds nested cycle trees, updates block-to-cycle maps, and supports limited incremental maintenance for critical-edge splitting.
- Risks: cycle identity is DFS-dependent by design; block numbering must stay valid (`verifyBlockNumberEpoch`); `ExitBlocksCache` correctness depends on every mutator clearing caches; `addBlockToCycle` appends blocks to parents but preserves insertion order rather than true traversal order (`FixMe`).
- Study notes: read `run()` first for discovery, then `dfs()` for numbering invariants, then `moveTopLevelCycleToNewParent()`/`updateDepth()` for nesting repair; debug-only verification encodes most structural assumptions.
