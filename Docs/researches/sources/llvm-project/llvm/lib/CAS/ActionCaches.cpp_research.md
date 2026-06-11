# Research: sources/llvm-project/llvm/lib/CAS/ActionCaches.cpp

Source group: `group-006267-c8e06fb66885`
Grouped report: `Docs/researches/groups/group-006267-c8e06fb66885_research.md`

## `sources/llvm-project/llvm/lib/CAS/ActionCaches.cpp`
- Purpose: implements concrete action cache backends: in-memory, standalone on-disk, and unified-on-disk-cache-backed variants.
- Important symbols: `InMemoryActionCache`, `OnDiskActionCache`, `UnifiedOnDiskActionCache`, `createResultCachePoisonedError()`, and factory functions `createInMemoryActionCache()`, `createOnDiskActionCache()`, `builtin::createActionCacheFromUnifiedOnDiskCache()`.
- Dependencies/integration: uses BLAKE3-sized entries, `ThreadSafeTrieRawHashMap` for memory cache, `OnDiskKeyValueDB` for standalone persistence, and `UnifiedOnDiskCache` to map action keys to graph object IDs.
- Risks: all backends enforce write-once semantics and treat divergent rewrites as cache poisoning. The `CanBeDistributed` flag is currently ignored in implementations shown here, which may matter if callers expect differentiated behavior.
- Study notes: compare `putImpl()` implementations; each stores an encoded result identity then verifies observed vs expected bytes/IDs to catch collisions or corrupted state.
