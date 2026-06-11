# Research: sources/llvm-project/llvm/include/llvm/ADT/SparseMultiSet.h

Source group: `group-006155-134b27f98158`
Grouped report: `Docs/researches/groups/group-006155-134b27f98158_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/SparseMultiSet.h`
- Purpose: multiset variant of `SparseSet` for small unsigned-key universes where each key may map to multiple values. It trades memory for fast `find/insert/erase/clear` while preserving per-key insertion order.
- Important symbols: internal `SMSNode` stores `ValueT` plus in-dense-vector doubly-linked-list indices; `Dense` is `SmallVector<SMSNode, 8>`; `Sparse` indexes list heads; tombstones and `FreelistIdx/NumFree` preserve iterator stability and recycle slots.
- Dependencies/integration: builds directly on `SparseSet` indexing traits (`SparseSetValFunctor`) and `SmallVector`; `setUniverse()` allocates `Sparse` with `safe_calloc`.
- Risks: raw `SparseT *Sparse` is manually managed; callers must set a correct universe first; correctness assumes keys do not mutate after insertion; per-key iterators are only valid within the equivalence class, not across the whole container.
- Study notes: key operations are “list manipulation inside dense storage”: `insert` appends to a key’s tail, `erase` unlinks then tombstones, `findIndex` probes sparse-array strides to locate the current list head.
