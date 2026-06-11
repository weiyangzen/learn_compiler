# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeEnumModules.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeEnumModules.cpp`
- Enumerates compilands/modules using `NativeSession`’s `SymbolCache`.
- `getChildCount()` delegates to `getNumCompilands()`, and `getChildAtIndex()` uses `getOrCreateCompiland(N)`.
- Integration is the implementation of `Exe`-scope `findChildren(PDB_SymType::Compiland)`.
