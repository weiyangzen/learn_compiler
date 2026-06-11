# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeRawSymbol.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeRawSymbol.h`
Base native implementation of `IPDBRawSymbol`; it defines the full raw PDB symbol query surface and stores the shared identity state `Session`, `Tag`, and `SymbolId`. Key points are the `initialize()` hook used by `SymbolCache`, the many overridable accessors/finders, and the `dump` interface for structural inspection. Dependencies are the generic PDB interfaces plus `NativeSession`; integration-wise this is the abstraction every native symbol subclass hangs off. Risk/study note: most methods are declared but not specialized here, so default/unsupported-property behavior lives elsewhere and is central to correctness.
