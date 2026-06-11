# Research: sources/llvm-project/llvm/lib/DebugInfo/CodeView/MergingTypeTableBuilder.cpp

Source group: `group-006321-3ba6f559a7ab`
Grouped report: `Docs/researches/groups/group-006321-3ba6f559a7ab_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/MergingTypeTableBuilder.cpp`
- Purpose: builds a locally hashed deduplicated type table, using record-content hashes plus byte equality rather than cross-stream global hashes.
- Important symbols: similar collection API to `GlobalTypeTableBuilder`; `insertRecordAs` hashes the record, interns a stable copy into `SeenRecords`, and updates the caller’s `ArrayRef` to stable storage; `insertRecordBytes`, `insertRecord`, and `replaceType` provide insertion/update paths.
- Dependencies / integration / risks: relies on `LocallyHashedType`, `hash_value`, `BumpPtrAllocator`, and 4-byte-aligned record storage. Unlike the global builder, it does not retain a separate hash array. `getTypeName` is also unimplemented.
