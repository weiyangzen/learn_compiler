# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/ForwardDeclChecker.cpp

Source group: `group-004999-0fa1b85140d2`
Grouped report: `Docs/researches/groups/group-004999-0fa1b85140d2_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/ForwardDeclChecker.cpp`
- Purpose: AST-only WebKit checker that flags forward-declared pointee/interface types used in members, locals, receivers, and call parameters where full definitions are required by project rules.
- Important symbols: `ForwardDeclChecker`, `visitTypedef`, `isUnknownType`, `visitRecordDecl`, `visitVarDecl`, `visitCallExpr`, `visitConstructExpr`, `visitObjCMessageExpr`, `reportBug`.
- Dependencies: `RetainTypeChecker` to exempt unretained Cocoa/CF cases, `RecursiveASTVisitor`, `PtrTypesSemantics`, `DiagOutputUtils`.
- Integration role: runs on the translation unit and performs its own AST traversal because default analyzer AST hooks skip template instantiations and lambdas.
- Risks: `isUnknownType` is pointer-pointee oriented and only cares about forward-declared C++ record pointees; template specialization definition discovery is partial and heuristic; system-header typedefs populate `SystemTypes` exemptions globally.
- Study notes: the checker tracks `DeclWithIssue` so emitted `BasicBugReport`s point back to the owning function/method context; Objective-C forward interfaces are treated as safe.
