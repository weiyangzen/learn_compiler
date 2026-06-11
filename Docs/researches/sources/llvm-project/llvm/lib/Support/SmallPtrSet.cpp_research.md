# Research: sources/llvm-project/llvm/lib/Support/SmallPtrSet.cpp

Source group: `group-006389-6ea5993a0c73`
Grouped report: `Docs/researches/groups/group-006389-6ea5993a0c73_research.md`

## `sources/llvm-project/llvm/lib/Support/SmallPtrSet.cpp`
- Out-of-line implementation for `SmallPtrSet` growth, probing, deletion, copying, moving, and swapping between inline-small and heap-big modes.
- Uses `DenseMapInfo<void *>` hashing and open addressing; `eraseFromBucket` is Knuth TAOCP Algorithm R, and `Grow` reinserts all non-empty, non-tombstone entries into a fresh table.
- Risks/study notes: correctness depends on marker invariants and tombstone handling; `swap` has a visible `FIXME` assuming identical small sizes, so template/config mismatches matter.
