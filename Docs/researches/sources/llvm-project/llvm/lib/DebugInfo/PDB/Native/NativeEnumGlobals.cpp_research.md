# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeEnumGlobals.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeEnumGlobals.cpp`
- Enumerator over global-symbol table entries filtered by requested `SymbolKind` values.
- On construction it reads `GlobalsStream::getGlobalsTable()`, fetches records from `SymbolStream`, filters by kind, and stores matching offsets. `getChildAtIndex()` resolves offsets through `SymbolCache`.
- Integration is lazy symbol materialization for exe/global scope queries. Risk: filter cost is upfront linear scan of the full globals table.
