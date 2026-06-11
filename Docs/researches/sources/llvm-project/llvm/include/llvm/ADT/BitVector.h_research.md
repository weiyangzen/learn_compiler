# Research: sources/llvm-project/llvm/include/llvm/ADT/BitVector.h

Source group: `group-006150-cd513295ff4b`
Grouped report: `Docs/researches/groups/group-006150-cd513295ff4b_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/BitVector.h`
Purpose: dynamic bitset with efficient set-bit iteration, range operations, logical ops, and compact storage.

Important symbols/configuration:
- Stores `SmallVector<BitWord>` plus explicit bit `Size`; `BitWord` is `uintptr_t`, so implementation adapts to 32- or 64-bit hosts.
- `reference` proxy supports mutable `operator[]`.
- Rich search API: `find_first/next/prev`, unset-bit variants, range-restricted searches.
- Supports range `set/reset`, whole-vector bitwise ops, shifts, mask application, portable 32-bit mask helpers, and iterators over set bits.

Dependencies:
- Uses `ArrayRef`, `DenseMapInfo`, `iterator_range`, `MathExtras`, `SmallVector`.

Integration role:
- General-purpose sparse/dense flag tracking for analyses, register sets, liveness, CFG/dataflow bookkeeping, and compact masks.

Risks:
- Iterators over set bits are invalidated by `resize`/`reserve`.
- Shift operators assert `N <= Size`; unlike some bitset APIs, overshifting is not silently clamped.
- `DenseMapInfo` uses a special “invalid” tombstone encoding by mutating `Size`; code must not treat that state as a normal empty vector.
- Host word size affects storage granularity, though public semantics remain stable.

Study notes:
- The most important invariants are “unused high bits are always cleared” and “logical size is separate from storage capacity.”
- Search helpers and range set/reset are where most nontrivial logic lives.
