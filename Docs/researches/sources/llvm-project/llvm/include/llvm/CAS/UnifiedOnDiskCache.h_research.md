# Research: sources/llvm-project/llvm/include/llvm/CAS/UnifiedOnDiskCache.h

Source group: `group-006168-ec7fd2703b6a`
Grouped report: `Docs/researches/groups/group-006168-ec7fd2703b6a_research.md`

## `sources/llvm-project/llvm/include/llvm/CAS/UnifiedOnDiskCache.h`
- Purpose: orchestrates a unified on-disk graph DB plus key-value DB, with size-limit enforcement, validation, and garbage collection semantics across primary/upstream stores.
- Important symbols: `open`, `validateIfNeeded`, `close`, `setSizeLimit`, `getStorageSize`, `hasExceededSizeLimit`, `needsGarbageCollection`, static and instance `collectGarbage`, `getObjectIDFromValue`, `getValueFromObjectID`.
- Dependencies/integration: owns `OnDiskGraphDB` and `OnDiskKeyValueDB` pairs for primary/upstream, tracks logger and process-wide directory state through lock FD and GC flags.
- Risks/study notes: comments define important lifecycle rules: open instances prevent data from becoming collectible, and GC is explicit/concurrent; validation can run out-of-process via `llvm-cas`; `close` side effects matter because size limits are enforced at shutdown.
