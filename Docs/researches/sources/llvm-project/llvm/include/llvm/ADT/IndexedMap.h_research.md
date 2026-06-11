# Research: sources/llvm-project/llvm/include/llvm/ADT/IndexedMap.h

Source group: `group-006152-bd503d49b334`
Grouped report: `Docs/researches/groups/group-006152-bd503d49b334_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/IndexedMap.h`
- Purpose: simple dense index-based map from a key functor to a `SmallVector` slot.
- Important symbols: `IndexedMap<T, ToIndexT>`, default `detail::IdentityIndex`, `NullVal`, `grow`, `resize`, `inBounds`, and `operator[]`.
- Dependencies: only `SmallVector`/`STLExtras`; storage intentionally prefers `SmallVector<T,0>` over `std::vector`.
- Integration role: useful where keys already have compact integer identities and direct indexing is preferable to hashing or trees.
- Risks: `operator[]` is assertion-guarded rather than self-growing; callers must `grow()`/`resize()` first; “missing” is represented by `NullVal`, so the mapped type must tolerate that convention.
- Study notes: there is no erase or sparse optimization; this is a very lightweight utility for hot paths with dense indices.
