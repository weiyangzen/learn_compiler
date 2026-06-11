# Research: sources/llvm-project/llvm/lib/CAS/OnDiskKeyValueDB.cpp

Source group: `group-006267-c8e06fb66885`
Grouped report: `Docs/researches/groups/group-006267-c8e06fb66885_research.md`

## `sources/llvm-project/llvm/lib/CAS/OnDiskKeyValueDB.cpp`
- Purpose: implements a fixed-key-size/fixed-value-size on-disk trie-backed key/value database, used here for action-cache storage.
- Important symbols: `OnDiskKeyValueDB::put()`, `get()`, `open()`, `validate()`, and helper `validateOnDiskKeyValueDB()`.
- Dependencies/integration: built on `OnDiskTrieRawHashMap`, optionally paired with `UnifiedOnDiskCache` so cache misses can be faulted in from upstream and values can be validated as object IDs against an `OnDiskGraphDB`.
- Risks: value size is strict and enforced at write time. When unified-cache integration is enabled, cache correctness depends on object-ID validation across primary/upstream graph DBs.
- Study notes: compared to `OnDiskGraphDB`, this file is intentionally simple: fixed-size blobs plus optional upstream fault-in semantics.
