# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/PDBStringTable.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/PDBStringTable.h`
Reader for the `/names` stream. Important APIs expose header fields, string-by-id and id-by-string lookup, the raw id array, and the underlying `DebugStringTableSubsectionRef`; internal phases are `readHeader`, `readStrings`, `readHashTable`, and `readEpilogue`. Dependencies are binary stream readers, endian-aware arrays, and CodeView string-table helpers. Integration-wise this is used by `PDBFile` and other readers that need stable string ids. Risk/study note: the header stores raw pointers/references into stream-backed data, so lifetime depends on the backing stream remaining valid.
