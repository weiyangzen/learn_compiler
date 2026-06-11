# Research: sources/llvm-project/llvm/include/llvm/ADT/SparseSet.h

Source group: `group-006155-134b27f98158`
Grouped report: `Docs/researches/groups/group-006155-134b27f98158_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/SparseSet.h`
- Purpose: sparse-set implementation from Briggs/Torczon for fast membership over a moderately sized integer universe using a dense vector plus sparse index array.
- Important symbols: `SparseSetValTraits` / `SparseSetValFunctor` decouple stored value from key/index; `Dense` is `SmallVector<ValueT, 8>`; `Sparse` is a `unique_ptr<SparseT[]>`; `findIndex` uses strided probing based on `SparseT` width.
- Dependencies/integration: requires `safe_calloc` and `SmallVector`; designed so values can be “fat” objects exposing `getSparseSetIndex()`.
- Risks: universe must be set before use; key mutation after insertion breaks invariants; `erase(iterator)` swaps in `Dense.back()` and updates sparse state, so iteration order is not stable after erasure and all iterators are invalidated.
- Study notes: the key idea is `Sparse[key]` stores a starting dense index modulo a stride (`max(SparseT)+1`), enabling smaller sparse cells at the cost of more probing when the set grows.
