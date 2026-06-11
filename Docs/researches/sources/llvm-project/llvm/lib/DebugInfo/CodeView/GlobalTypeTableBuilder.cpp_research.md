# Research: sources/llvm-project/llvm/lib/DebugInfo/CodeView/GlobalTypeTableBuilder.cpp

Source group: `group-006321-3ba6f559a7ab`
Grouped report: `Docs/researches/groups/group-006321-3ba6f559a7ab_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/GlobalTypeTableBuilder.cpp`
- Purpose: builds a deduplicated global-hash-based CodeView type table, storing stable record bytes plus precomputed `GloballyHashedType` values.
- Important symbols: `nextTypeIndex`, `getFirst/getNext`, `contains`, `records`, `hashes`, and `reset` provide collection behavior; `insertRecordBytes` computes a global hash using prior hashes; `insertRecord(ContinuationRecordBuilder&)` handles split records; `replaceType` swaps an existing slot if a duplicate is not already present.
- Dependencies / integration / risks: integrates with `GloballyHashedType::hashType`, `BumpPtrAllocator`, and continuation record handling. Record sizes must be `< UINT32_MAX` and 4-byte aligned; those are enforced with asserts, not recoverable errors. `getTypeName` is unimplemented, so this builder is for storage/merging, not naming.
