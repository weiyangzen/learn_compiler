# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ObjCUnusedIVarsChecker.cpp

Source group: `group-004995-03164a6d1085`
Grouped report: `Docs/researches/groups/group-004995-03164a6d1085_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ObjCUnusedIVarsChecker.cpp`
- Purpose: AST checker for private ivars declared but never referenced in implementation methods or synthesized property accessors.
- Important symbols: `IvarUsageMap`, overloads of `Scan(...)` for statements, property impls, containers, and translation-unit-level functions; `checkObjCUnusedIvar()`.
- Integration role: runs on `ObjCImplementationDecl`, seeds candidate ivars from the interface, scans implementation bodies and visible category implementations, then scans same-file C functions for additional references.
- Risks: categories outside visible implementations or other translation units are not seen; warnings already acknowledge possible category use; only private ivars are considered.
- Study notes: special handling for `PseudoObjectExpr` and `BlockExpr` avoids missing ivar uses hidden behind property syntax or block bodies.
