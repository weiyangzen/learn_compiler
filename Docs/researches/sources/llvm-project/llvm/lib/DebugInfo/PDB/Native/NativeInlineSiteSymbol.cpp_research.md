# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeInlineSiteSymbol.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeInlineSiteSymbol.cpp`
- Models an inline call-site symbol and reconstructs inlinee name plus synthetic line info for a queried VA.
- Key logic: `getName()` decodes IPI/TPI func/member-func IDs into qualified names; `getLineOffset()` interprets binary annotation opcodes to derive file/line deltas; `findInlineeLinesByVA()` combines inlinee-line tables and checksums to return `NativeLineNumber`.
- Integration crosses `ModuleDebugStreamRef`, `TpiStream`, `PDBFile`, `SymbolCache`, and CodeView inlinee metadata. Risk: annotation decoding is stateful and easy to get wrong; corruption mostly degrades to empty results.
