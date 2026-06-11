# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ObjCContainersASTChecker.cpp

Source group: `group-004995-03164a6d1085`
Grouped report: `Docs/researches/groups/group-004995-03164a6d1085_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ObjCContainersASTChecker.cpp`
- Purpose: AST checker for CoreFoundation container creation APIs receiving arrays that are not pointer-sized element arrays.
- Important symbols: `WalkAST`, `hasPointerToPointerSizedType()`, `VisitCallExpr()`, `getCalleeName()`.
- Integration role: manual AST walk over call expressions in function bodies; diagnoses `CFArrayCreate`, `CFSetCreate`, and `CFDictionaryCreate`.
- Risks: conservative pointer-size heuristic can accept incomplete types and null pointer constants; only direct callee names are handled.
- Study notes: dictionary checking validates both keys and values arrays, and the diagnostic intentionally refers to user-facing 1-based argument numbering.
