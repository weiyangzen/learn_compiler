# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeFunctionSymbol.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeFunctionSymbol.cpp`
- Concrete function symbol for `S_LPROC32`/`S_GPROC32`, storing `ProcSym` plus the symbol-record offset within a module stream.
- Exposes address/length/name and implements `findInlineFramesByVA()` by scanning nested `S_INLINESITE` records between the proc record and its `End`, using inline annotation decoding to test containment.
- Integration depends on `NativeSession::moduleIndexForVA`, `ModuleDebugStreamRef`, `SymbolDeserializer`, and `SymbolCache`. Risk: inline matching is annotation-driven and assumes symbol nesting/offsets are well-formed.
