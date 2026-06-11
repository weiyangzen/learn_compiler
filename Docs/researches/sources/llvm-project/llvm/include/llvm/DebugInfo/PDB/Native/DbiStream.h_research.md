# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/DbiStream.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/DbiStream.h`
Purpose: readonly view over the DBI stream (stream 3) in a PDB. Important symbols: header accessors, substream accessors (section contributions, sec map, modi, file info, type server map, EC), debug-stream lookup by `DbgHeaderType`, module list, section headers, old/new FPO access, section-map visitation, and EC-name lookup. Dependencies/integration: central native PDB metadata stream, backed by a `BinaryStream`, `DbiModuleList`, `MappedBlockStream`, and CodeView frame-data helpers. Risks/study notes: several substreams are lazily initialized/reloaded; section contribution format versioning (`SectionContrib` vs `SectionContrib2`) is an explicit compatibility concern.
