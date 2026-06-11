# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/GlobalsStream.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/GlobalsStream.h`
Purpose: readonly parser/view for the PDB globals/publics hash table stream. Important symbols: `GSIHashIterator`, `IPHR_HASH = 4096`, `GSIHashTable` with header/records/bitmap/buckets and `read()`, plus `GlobalsStream::findRecordsByName()`. Dependencies/integration: used with `SymbolStream` and mapped MSF streams to resolve names to symbol record offsets. Risks/study notes: record offsets on disk are intentionally off-by-one and normalized in `GSIHashIterator`; hash-table parsing must align with the exact GSI on-disk layout.
