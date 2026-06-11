# Research: sources/llvm-project/clang/test/InterfaceStubs/unresolved-using-typename.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InterfaceStubs/unresolved-using-typename.cpp`
Purpose: AST coverage for `using typename` dependent-name lookup. Important symbols: templates `C1`, `C2`, and `C1<T>::Repr` reference. Integration: symbol-free parse/traversal test. Risk/study: targets a historically fragile dependent-name node kind.
