# Research: sources/llvm-project/llvm/include/llvm/ADT/StringMap.h

Source group: `group-006155-134b27f98158`
Grouped report: `Docs/researches/groups/group-006155-134b27f98158_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/StringMap.h`
- Purpose: LLVM’s string-keyed hash table specialized for efficient storage of key bytes alongside values.
- Important symbols: `StringMapImpl` owns bucket array state (`TheTable`, `NumBuckets`, tombstones, hash side table) and probing/rehash/removal logic; `StringMap<ValueTy, AllocatorTy>` adds typed entries, allocator support, iterators, `try_emplace`, `insert_or_assign`, lookup, erase, and equality.
- Dependencies/integration: depends on `StringMapEntry.h` for tail-allocated entries, `AllocatorBase` abstractions, pointer-like tombstone encoding, and custom iterators. `keys()` exposes key-only iteration via `StringMapKeyIterator`.
- Risks: manual memory management and tombstone bookkeeping are central; hash function stability is explicitly not guaranteed; iterator validity follows open-addressed hash-table behavior and is affected by insertion/rehash/erase.
- Study notes: internal layout matters: bucket pointers plus a parallel stored-hash array; copy construction duplicates entries bucket-for-bucket, including tombstones, rather than rebuilding a clean table.
