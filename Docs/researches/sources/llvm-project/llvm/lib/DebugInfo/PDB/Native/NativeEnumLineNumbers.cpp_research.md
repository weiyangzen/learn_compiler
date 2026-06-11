# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeEnumLineNumbers.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeEnumLineNumbers.cpp`
- Minimal enumerator wrapper over `std::vector<NativeLineNumber>`.
- Provides count/index/reset/next semantics for `IPDBLineNumber`. Integration is via `SymbolCache` and inline-site lookups.
- Risk/study note: `getNext()` relies on `getChildAtIndex(Index++)`, so exhaustion is safe but no separate bounds guard exists before increment.
