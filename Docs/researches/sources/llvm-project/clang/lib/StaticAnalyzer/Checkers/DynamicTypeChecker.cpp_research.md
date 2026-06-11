# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/DynamicTypeChecker.cpp

Source group: `group-004991-f297eea81c58`
Grouped report: `Docs/researches/groups/group-004991-f297eea81c58_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/DynamicTypeChecker.cpp`
- Purpose: observer checker that reports mismatches between tracked dynamic type and static cast target type, mainly for Objective-C object pointers.
- Important symbols: `DynamicTypeChecker` uses `check::PostStmt<ImplicitCastExpr>`; `DynamicTypeBugVisitor` explains where the tracked type was inferred; `reportTypeError()` formats the mismatch diagnostic.
- Dependencies: depends on `DynamicTypeInfo` produced elsewhere, `BugReporterVisitor`, and ObjC subtype checks through `ASTContext::canAssignObjCInterfaces`.
- Integration role: only handles `CK_BitCast` implicit casts, strips `kindof`, ignores specialized ObjC generics to avoid duplicate reports with the generics checker, and accepts cases where the tracked type may be a subclass.
- Risks: C++ support is explicitly TODO; only works when regions have valid tracked dynamic types; skips interfaces without definitions, which avoids noise but hides some mismatches.
- Study notes: diagnostic visitor compares state vs predecessor to emit a note only when tracked type changes; bug report marks the region interesting and highlights the cast source range.
