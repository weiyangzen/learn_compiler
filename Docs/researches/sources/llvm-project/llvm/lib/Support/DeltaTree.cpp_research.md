# Research: sources/llvm-project/llvm/lib/Support/DeltaTree.cpp

Source group: `group-006386-663f1cbf0b47`
Grouped report: `Docs/researches/groups/group-006386-663f1cbf0b47_research.md`

## `sources/llvm-project/llvm/lib/Support/DeltaTree.cpp`
- Purpose: B-tree-like structure tracking cumulative text/source deltas by file offset.
- Important symbols/config: internal `SourceDelta`, `DeltaTreeNode`, `DeltaTreeInteriorNode`, `DoInsertion`, `DoSplit`, `RecomputeFullDeltaLocally`, public `DeltaTree::AddDelta`, `getDeltaAt`.
- Dependencies: `ADT/DeltaTree.h`, `Casting.h`, `cstring`.
- Integration role: supports rewrite/edit systems that need fast offset remapping after insertions/deletions.
- Risks: copy constructor only supports copying an empty tree; zero-delta merged entries are intentionally retained instead of erased; implementation uses manual memory management and raw `memmove`/`memcpy`.
- Study notes: each node caches subtree `FullDelta`, which is the key optimization enabling `getDeltaAt` without full traversal; tree width factor is fixed at 8.
