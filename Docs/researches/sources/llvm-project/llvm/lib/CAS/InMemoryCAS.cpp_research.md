# Research: sources/llvm-project/llvm/lib/CAS/InMemoryCAS.cpp

Source group: `group-006267-c8e06fb66885`
Grouped report: `Docs/researches/groups/group-006267-c8e06fb66885_research.md`

## `sources/llvm-project/llvm/lib/CAS/InMemoryCAS.cpp`
- Purpose: implements the builtin in-memory CAS object store with hash-indexed deduplication.
- Important symbols: `InMemoryObject` hierarchy (`InMemoryRefObject`, `InMemoryInlineObject`), `InMemoryCAS`, `indexHash()`, `storeImpl()`, `storeFromNullTerminatedRegion()`, `loadIfExists()`, `getID()`, `getReference()`, `forEachRef()`, `createInMemoryCAS()`.
- Dependencies/integration: uses `ThreadSafeTrieRawHashMap` keyed by digest, `LazyAtomicPointer` to coordinate first-writer wins, and thread-safe bump allocators for objects and retained mapped-file regions.
- Risks: dedup is purely hash-based, so correctness assumes upstream hashing is collision-resistant. `storeFromNullTerminatedRegion()` retains mmapped regions only when the winning node directly references that map; lifetime handling is subtle but intentional.
- Study notes: two storage forms exist: referenced external data (`RefNode`) and inline co-allocated refs+data (`InlineNode`). Object handles/refs are raw pointer encodings.
