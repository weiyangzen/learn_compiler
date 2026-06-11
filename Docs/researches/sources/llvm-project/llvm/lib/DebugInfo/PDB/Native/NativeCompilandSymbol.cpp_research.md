# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeCompilandSymbol.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeCompilandSymbol.cpp`
- Concrete `NativeRawSymbol` for a compiland/module, backed by a copied `DbiModuleDescriptor`.
- Exposes DIA-like semantics: `getLibraryName()` returns `getObjFileName()`, `getName()` returns `getModuleName()`, and `isEditAndContinueEnabled()` reflects `Module.hasECInfo()`.
- Integration is through `SymbolCache`/`NativeEnumModules`; study note: comments call out the intentionally “backwards” naming to match DIA behavior.
