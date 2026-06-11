# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/NoDeleteChecker.cpp

Source group: `group-004999-0fa1b85140d2`
Grouped report: `Docs/researches/groups/group-004999-0fa1b85140d2_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/NoDeleteChecker.cpp`
- Purpose: validates correct use of `[[clang::annotate_type("webkit.nodelete")]]` on functions by ensuring they cannot destruct objects through parameters or body behavior.
- Important symbols: `NoDeleteChecker`, `visitFunctionDecl`, `TrivialFunctionAnalysis TFA`, `isNoDeleteFunction`.
- Dependencies: `DynamicRecursiveASTVisitor`, `PtrTypesSemantics` for annotation lookup and triviality analysis, `DiagOutputUtils`.
- Integration role: translation-unit AST pass over function bodies. It reports either non-trivial parameters or non-trivial code inside annotated functions.
- Risks: correctness is delegated heavily to `TrivialFunctionAnalysis`; any under-approximation there weakens this checker. Dependent contexts are skipped entirely.
- Study notes: the first non-trivial parameter short-circuits body analysis; otherwise the first offending statement returned by `TFA.isTrivial(..., &OffendingStmt)` anchors the report range.
