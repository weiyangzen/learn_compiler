# Research: sources/llvm-project/llvm/lib/DebugInfo/CodeView/TypeHashing.cpp

Source group: `group-006321-3ba6f559a7ab`
Grouped report: `Docs/researches/groups/group-006321-3ba6f559a7ab_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/TypeHashing.cpp`
- Purpose: implements local and global hashing for CodeView type records, enabling deduplication and stream merging.
- Important symbols: `DenseMapInfo` sentinels for `LocallyHashedType`/`GloballyHashedType`; `LocallyHashedType::hashType` hashes raw bytes; `GloballyHashedType::hashType` discovers embedded type/index references, hashes non-reference bytes directly, and hashes referenced records by their previously computed hashes using truncated 8-byte BLAKE3.
- Dependencies / integration / risks: depends on `discoverTypeIndices` and prior-hash arrays. If a record references an unhashed prior record, global hashing returns an empty hash sentinel and defers progress to the caller. That makes topological ordering or multi-pass handling important.
