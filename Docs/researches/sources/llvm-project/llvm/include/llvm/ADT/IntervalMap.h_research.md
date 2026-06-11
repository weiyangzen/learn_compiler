# Research: sources/llvm-project/llvm/include/llvm/ADT/IntervalMap.h

Source group: `group-006152-bd503d49b334`
Grouped report: `Docs/researches/groups/group-006152-bd503d49b334_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/IntervalMap.h`
- Purpose: coalescing interval map optimized for small key/value types, with inline storage for small cases and a custom B+-tree once it outgrows the root.
- Important symbols: traits `IntervalMapInfo` and `IntervalMapHalfOpenInfo`; implementation types `NodeBase`, `NodeSizer`, `NodeRef`, `LeafNode`, `BranchNode`, and `Path`; public `IntervalMap` root-mode switching (`root leaf` vs `branched`), iterators with in-place mutation, and `IntervalMapOverlaps` for overlap traversal between maps.
- Dependencies: `PointerIntPair`, `SmallVector`, bump/recycling allocators, and careful cache-line sizing. Node sizes are encoded in low pointer bits, relying on cache-line alignment.
- Integration role: provides compact interval storage with automatic coalescing and ordered compressed iteration, suited to register allocation/live-range style workloads where intervals dominate.
- Risks: inserts assume no conflicting overlaps except same-value coalescing; complexity is high around root branching/splitting, sibling redistribution, and iterator mutation; performance is tuned for small POD-like key/value sizes, and comments recommend `std::map` for large objects.
- Study notes: start with the public `insert`/`lookup`/iterator API, then read `LeafNode::insertFrom`, `branchRoot`, `splitRoot`, and iterator `overflow`/`treeErase`; `IntervalMapOverlaps` is a useful standalone utility layered on top of the iterator semantics.
