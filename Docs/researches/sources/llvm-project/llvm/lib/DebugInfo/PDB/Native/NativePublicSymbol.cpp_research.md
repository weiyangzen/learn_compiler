# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativePublicSymbol.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativePublicSymbol.cpp`
- Wraps a `PublicSym32` CodeView record as a PDB public symbol.
- Exposes name, section/offset, RVA, and VA through `NativeSession`.
- Integration is via `PublicsStream` lookups in `SymbolCache::findPublicSymbolBySectOffset()`.
