# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/GlobalsStream.cpp

Source group: `group-006327-ba2e6b2505b3`
Grouped report: `Docs/researches/groups/group-006327-ba2e6b2505b3_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/GlobalsStream.cpp`
Purpose: reads the native globals/public hash-table stream and supports name-based lookup into a `SymbolStream`. Important symbols: `GlobalsStream::reload`, `findRecordsByName`, `GSIHashTable::read`, and helper readers for GSI header/records/buckets. Dependencies/integration: depends on MSF mapped streams, `SymbolStream`, PDB hash functions, and raw GSI record layouts. Risks/study notes: compressed-bucket decoding and the hardcoded `12`-byte inflated-record stride are format assumptions taken from reference behavior; name lookup is exact string match after bucket selection.
