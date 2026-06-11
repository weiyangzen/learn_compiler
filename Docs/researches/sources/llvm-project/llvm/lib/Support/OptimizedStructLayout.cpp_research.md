# Research: sources/llvm-project/llvm/lib/Support/OptimizedStructLayout.cpp

Source group: `group-006388-9b2de14c11fd`
Grouped report: `Docs/researches/groups/group-006388-9b2de14c11fd_research.md`

## `sources/llvm-project/llvm/lib/Support/OptimizedStructLayout.cpp`
- Purpose: computes a compact field order/layout for structs with a fixed-prefix and flexible suffix.
- Important symbols: `performOptimizedStructLayout`, debug helper `checkValidLayout`, local `AlignmentQueue`, greedy `tryAddBestField`.
- Dependencies/integration: uses alignment math, sorting, and in-place field mutation through `OptimizedStructLayoutField`; intended for data layout optimization utilities.
- Risks/study notes: the file explicitly documents that the algorithm is heuristic, not globally optimal. It temporarily reuses `Field::Scratch` for original-order numbering and intrusive queue links, so callers must treat input as fully mutable during layout.
