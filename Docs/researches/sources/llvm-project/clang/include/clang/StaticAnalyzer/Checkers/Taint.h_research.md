# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Checkers/Taint.h

Source group: `group-004814-1e82db14ed22`
Grouped report: `Docs/researches/groups/group-004814-1e82db14ed22_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Checkers/Taint.h`
- Purpose: Declares the core taint-tracking API used by taint-producing and taint-consuming checkers.
- Important symbols/configuration: `TaintTagType`, `TaintTagGeneric`, `addTaint`, `removeTaint`, `addPartialTaint`, `isTainted`, `getTaintedSymbols`, `printTaint`, `dumpTaint`. Overloads exist for `Expr`, `SVal`, `SymbolRef`, and `MemRegion`.
- Dependencies: Uses `ProgramStateRef`, `BugReporterVisitors.h`, and path-sensitive symbolic primitives. Taint is represented as analyzer state, not as AST annotations.
- Integration role: Shared utility layer for `TaintPropagationChecker`, `GenericTaintChecker`, `TaintedAllocChecker`, `TaintedDivChecker`, and any checker that wants taint-aware reasoning.
- Risks: Multiple overload sets and “partial taint” support imply subtle region-vs-symbol semantics; incorrect choice can under- or over-taint. `TaintTagType` allows multiple taint classes, but most APIs default to generic taint, so callers must opt into precision.
- Study notes: The `getTaintedSymbolsImpl(..., returnFirstOnly)` family suggests public helpers are built on a common traversal engine with optimized early-exit behavior.
