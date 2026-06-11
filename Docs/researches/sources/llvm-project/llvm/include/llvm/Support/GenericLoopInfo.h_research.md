# Research: sources/llvm-project/llvm/include/llvm/Support/GenericLoopInfo.h

Source group: `group-006234-d5afc15a868e`
Grouped report: `Docs/researches/groups/group-006234-d5afc15a868e_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/GenericLoopInfo.h`
Purpose: declares generic loop and loop-forest abstractions over CFG-like graphs, centered on natural loops with a single entry header.

Important symbols/configuration: `LoopBase<BlockT, LoopT>` stores parent loop, subloops, ordered block list, and dense membership set; exposes loop queries such as `contains`, `isLoopExiting`, `getNumBackEdges`, exit/preheader/latch queries, mutation helpers, verification, and printing. `LoopInfoBase<BlockT, LoopT>` owns top-level loops, block-to-innermost-loop mapping, allocation, and high-level analysis/update APIs.

Dependencies/integration: depends on `GenericDomTree.h` for loop discovery and dominance-based reasoning; uses `GraphTraits` traversal utilities, `BumpPtrAllocator`, and block numbering support when available.

Risks: structure assumes natural loops only, not arbitrary SCCs. Many mutators require callers to keep `LoopInfoBase` mappings and hierarchy consistent. With `GraphHasNodeNumbers`, stale numbering is guarded by `BlockNumberEpoch` asserts. Destroyed loop pointers are intentionally left address-stable, so dereferencing invalid loops is a bug.

Study notes: this header is mostly API and invariants. The actual construction and many helpers are implemented in `GenericLoopInfoImpl.h`; read both together.
