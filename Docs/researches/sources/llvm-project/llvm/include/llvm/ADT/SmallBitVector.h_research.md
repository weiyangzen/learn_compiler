# Research: sources/llvm-project/llvm/include/llvm/ADT/SmallBitVector.h

Source group: `group-006154-8c6923bab579`
Grouped report: `Docs/researches/groups/group-006154-8c6923bab579_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/SmallBitVector.h`
Purpose: compact bitset optimized for small sizes by storing bits directly inside a tagged `uintptr_t`, with automatic promotion to heap-backed `BitVector` for larger cases. Important internals are the tagged field `X`, small-mode layout constants (`SmallNumRawBits`, `SmallNumSizeBits`, `SmallNumDataBits`), `reference`, mode switches, bit-finding methods, bulk bitwise ops, mask application helpers, and `DenseMapInfo<SmallBitVector>`.

Dependencies and integration: it builds on `BitVector`, `iterator_range`, and `MathExtras`, and presents nearly the same bitset surface area while reducing heap traffic for tiny vectors. Risks/study notes: the implementation is representation-heavy and pointer-tag dependent, invalidation uses a special `-1` sentinel for DenseMap tombstones, and mixed small/large-mode operations often fall back to per-bit loops, so performance characteristics vary sharply with size.
