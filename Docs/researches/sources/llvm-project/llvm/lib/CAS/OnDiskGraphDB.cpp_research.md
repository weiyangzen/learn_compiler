# Research: sources/llvm-project/llvm/lib/CAS/OnDiskGraphDB.cpp

Source group: `group-006267-c8e06fb66885`
Grouped report: `Docs/researches/groups/group-006267-c8e06fb66885_research.md`

## `sources/llvm-project/llvm/lib/CAS/OnDiskGraphDB.cpp`
- Purpose: implements the core on-disk CAS graph/object database, including indexing by digest, storage layout selection, standalone-file handling, validation, and upstream fault-in/import.
- Important symbols: `TrieRecord`, `DataRecordHandle`, `OnDiskGraphDB::open()`, `store()`, `storeFile()`, `load()`, `validate()`, `getReference()`, `getExistingReference()`, `getObjectData()`, `getInternalRefs()`, `faultInFromUpstream()`, `importFullTree()`, `importSingleNode()`, `recordStandaloneSizeIncrease()`, and standalone-temp-file helpers.
- Dependencies/integration: combines `OnDiskTrieRawHashMap` for digest index, `OnDiskDataAllocator` for pooled records, standalone files for large leaf/object payloads, `OnDiskCASLogger`, and optional upstream DB for lazy materialization.
- Risks: this is the most storage-sensitive file. It encodes object layout bits manually, uses atomic state transitions for `TrieRecord`, mixes pooled and standalone storage, and must preserve null-termination/alignment invariants. Fault-in/import policy (`SingleNode` vs `FullTree`) affects consistency and performance tradeoffs.
- Study notes: study in layers: index record format, data-record layout, store/load paths, then upstream import/fault-in. The comments at the top document the persistent file naming and storage schema well.
