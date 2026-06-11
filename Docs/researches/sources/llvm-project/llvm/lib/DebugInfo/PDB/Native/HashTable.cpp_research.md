# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/HashTable.cpp

Source group: `group-006327-ba2e6b2505b3`
Grouped report: `Docs/researches/groups/group-006327-ba2e6b2505b3_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/HashTable.cpp`
Purpose: serializes/deserializes sparse bit vectors used by native PDB hash-table structures. Important symbols: `readSparseBitVector` and `writeSparseBitVector`. Dependencies/integration: uses `BinaryStreamReader`/`Writer`, `SparseBitVector<>`, and `RawError` diagnostics. Study note: write side computes required words from `find_last() + 1`, so empty-vector behavior and bounds assumptions are worth checking in callers.
