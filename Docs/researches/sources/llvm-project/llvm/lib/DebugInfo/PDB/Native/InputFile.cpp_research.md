# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/InputFile.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/InputFile.cpp`
- Front door for either COFF objects, PDBs, or arbitrary buffers: `open()` identifies file magic, loads `COFFObjectFile` or `NativeSession`, and supports fallback unknown-file mode when allowed.
- Also provides shared helpers for module debug streams, CodeView section detection (`.debug$S`, `.debug$T`, `.debug$P`), lazy type/id collection creation, and `SymbolGroup` iteration over PDB modules or object-file subsections.
- Integration is broad: it bridges `PDBFile`, `DbiStream`, `ModuleDebugStreamRef`, object sections, checksum/string tables, and CLI-style filtering. Risks: some overloads skip explicit bounds checks before `getModuleDescriptor()`, and many parse helpers use `cantFail`, assuming prior structural validation.
