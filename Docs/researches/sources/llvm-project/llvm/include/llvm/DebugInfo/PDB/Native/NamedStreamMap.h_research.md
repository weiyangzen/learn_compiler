# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NamedStreamMap.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NamedStreamMap.h`
Purpose: implements the PDB named-stream map. Important symbols: `NamedStreamMapTraits`, `NamedStreamMap`, internal `HashTable<support::ulittle32_t>` from string-offset to stream number, string-buffer storage, and APIs for load/commit/hash/get/set. Dependencies/integration: used by the info stream to map stream names to indices. Risks/study notes: stream names are stored in a side buffer and keyed by offsets, so string-buffer lifetime and deterministic hashing are part of the on-disk contract.
