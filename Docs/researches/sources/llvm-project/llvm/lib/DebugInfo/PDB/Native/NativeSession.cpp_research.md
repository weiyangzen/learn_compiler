# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeSession.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeSession.cpp`
- Core native PDB session implementation: loads PDBs from buffers/paths/EXEs, owns `PDBFile` plus allocator, exposes global scope, symbol lookup, line lookup, injected sources, and VA/RVA/section mapping.
- Important pieces are `searchForPdb()`, `findSymbolByAddress()`, `parseSectionContribs()` building `AddrToModuleIndex`, and `getModuleDebugStream()`. Dependencies include `PDBFile`, `DbiStream`, `ModuleDebugStreamRef`, `SymbolCache`, COFF helpers, and `IntervalMap`.
- Integration role is the main `IPDBSession` backend for the native reader. Risks: many source-file/table APIs are stubbed to `nullptr`; address mapping uses DBI section headers in a simplified way and may intentionally tolerate negative RVAs or missing streams.
