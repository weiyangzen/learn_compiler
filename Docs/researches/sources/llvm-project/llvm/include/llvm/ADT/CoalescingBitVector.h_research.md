# Research: sources/llvm-project/llvm/include/llvm/ADT/CoalescingBitVector.h

Source group: `group-006151-a201c39401f3`
Grouped report: `Docs/researches/groups/group-006151-a201c39401f3_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/CoalescingBitVector.h`
Purpose: sparse-ish bitset optimized for contiguous runs by storing closed intervals in `IntervalMap<IndexT, char>`. Important APIs are `set/test/reset/test_and_set`, set algebra (`|=`, `&=`, `intersectWithComplement`), interval-based iteration via `const_iterator`, `find`, and `half_open_range`; it depends on `IntervalMap`, `SmallVector`, `iterator_range`, and debug streams, and integrates where ranges are denser than `SparseBitVector` but random membership queries still matter. Risks/study notes: `set(Index)` forbids duplicate sets and asserts, `count()` returns `unsigned`, iterator equality relies on cached interval bounds rather than raw iterator equality, and overlap/non-overlap helpers assume sorted, non-touching overlap intervals.
