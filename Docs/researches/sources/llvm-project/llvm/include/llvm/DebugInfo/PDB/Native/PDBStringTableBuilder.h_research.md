# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/PDBStringTableBuilder.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/PDBStringTableBuilder.h`
Writer for the `/names` stream. Important pieces are `StringTableHashTraits`, id/string lookup, serialized-size calculation, and staged commit steps for header, strings, hash table, and epilogue; storage is a `DebugStringTableSubsection`. Dependencies are binary stream writers and CodeView string-table helpers; integration-wise `PDBFileBuilder` uses this to assign stable string ids across emitted streams. Risk/study note: hash-table serialization must stay format-compatible with `PDBStringTable::reload`.
