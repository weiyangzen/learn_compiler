# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/HashTable.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/HashTable.h`
Purpose: generic closed-hash-table implementation for native PDB on-disk hash maps. Important symbols: sparse bitvector read/write helpers, `HashTableIterator`, `HashTable<ValueT>`, serialization/deserialization, `find_as`, `set_as`, and growth logic keyed by external traits. Dependencies/integration: reused by structures like `NamedStreamMap` and `InjectedSourceStream`; integrates with `BinaryStreamReader/Writer`. Risks/study notes: probing and tombstone handling are explicit; serialized format stores present/deleted sparse bitvectors and raw `(key, value)` pairs, so load/commit must stay in sync with the growth/load-factor policy.
