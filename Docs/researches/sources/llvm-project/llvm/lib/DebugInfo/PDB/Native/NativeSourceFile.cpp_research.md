# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeSourceFile.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeSourceFile.cpp`
- Implements `IPDBSourceFile` from a `FileChecksumEntry`.
- Resolves file names through the `/names` string table and exposes checksum bytes/type and unique ID. `getCompilands()` is unimplemented.
- Integration is through `SymbolCache` line-number materialization. Risk: filename resolution failures are suppressed into empty strings.
