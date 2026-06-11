# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/ModuleDebugStream.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/ModuleDebugStream.cpp`
- Parses per-module stream contents using sizes from `DbiModuleDescriptor`: symbol records, C11/C13 line substreams, debug subsections, and global refs.
- Key symbols are `reloadSerialize()`, `getSymbolArrayForScope()`, `symbols()`, and `findChecksumsSubsection()`. It depends on `BinaryStreamReader`, CodeView symbol/subsection arrays, and `limitSymbolArrayToScope`.
- Integration role is central for function lookup, line lookup, inline frames, and per-module checksum access. Risk: only one of C11/C13 is allowed; extra unread bytes are treated as corruption.
