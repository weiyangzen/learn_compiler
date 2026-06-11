# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/PDBStringTableBuilder.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/PDBStringTableBuilder.cpp`
- Writer for `/names`, mirroring the reader: emits header, serialized string data, bucketized hash table, and trailing string count.
- Notable implementation details are `computeBucketCount()`’s precomputed growth table to mimic Microsoft layout, and `writeHashTable()`’s open-addressed placement using `hashStringV1`.
- Integration is with `PDBFileBuilder` and injected-source naming. Study note: `StringTableHashTraits` truncates IDs to 16-bit-style hashes for `/src/headerblock` compatibility.
