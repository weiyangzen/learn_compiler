# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeLineNumber.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeLineNumber.cpp`
- Value object implementing `IPDBLineNumber`, holding line/column, section:offset, length, source-file ID, and compiland ID.
- Address conversion delegates to `NativeSession` for RVA/VA. `isStatement()` forwards to `LineInfo`.
- Integration is straightforward: created by `SymbolCache` and inline-site logic.
