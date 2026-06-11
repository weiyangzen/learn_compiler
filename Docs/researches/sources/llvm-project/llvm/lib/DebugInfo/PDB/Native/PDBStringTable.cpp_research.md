# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/PDBStringTable.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/PDBStringTable.cpp`
- Reader for the `/names` stream: parses `PDBStringTableHeader`, the serialized debug string table subsection, an ID hash table, and the trailing name count.
- `getIDForString()` performs open-addressed lookup using hash version 1 or 2; `getStringForID()` delegates to the parsed string subsection.
- Integration is central for file names, named streams, and injected-source metadata. Risk: `readHeader()` accepts only hash versions 1/2 and uses assertions for section-splitting invariants.
