# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeSession.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeSession.h`
Concrete `IPDBSession` for LLVM’s native PDB reader; it is the top-level façade for opening PDB/EXE inputs, symbol lookup, line lookup, source-file lookup, and table enumeration. Important members are owned `PDBFile`, `BumpPtrAllocator`, `SymbolCache`, the cached global scope id `ExeSymbol`, `LoadAddress`, and the `IntervalMap` from VA ranges to module indices. Dependencies include `PDBFile`, `SymbolCache`, DBI/module stream types, and `IPDBSession`; integration-wise this is the anchor object used by raw symbols and higher-level `PDBSymbol` wrappers. Risk/study note: address translation and module-range bookkeeping are subtle and correctness-sensitive, especially around load addresses and section contribution parsing.
