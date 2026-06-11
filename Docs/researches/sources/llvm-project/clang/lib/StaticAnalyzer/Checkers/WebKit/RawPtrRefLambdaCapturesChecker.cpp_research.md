# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/RawPtrRefLambdaCapturesChecker.cpp

Source group: `group-004999-0fa1b85140d2`
Grouped report: `Docs/researches/groups/group-004999-0fa1b85140d2_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/RawPtrRefLambdaCapturesChecker.cpp`
- Purpose: framework plus two concrete checkers for unsafe lambda captures of raw pointers/references: uncounted-or-unchecked and unretained.
- Important symbols: abstract `RawPtrRefLambdaCapturesChecker`, `visitLambdaExpr`, `reportBug`, `reportBugOnThisPtr`; concrete subclasses `UncountedLambdaCapturesChecker`, `UnretainedLambdaCapturesChecker`; complex `LocalVisitor` state such as `LambdasToIgnore`, `LambdaOwnerMap`, `ProtectedThisDecls`.
- Dependencies: `PtrTypesSemantics`, `ASTUtils`, `TrivialFunctionAnalysis`, optional `RetainTypeChecker`.
- Integration role: whole-TU AST pass that follows lambdas through direct uses, temporary wrappers, visitor/scope-exit helpers, and noescape parameter annotations before deciding whether capture diagnostics are needed.
- Risks: many WebKit-/STL-specific escape exemptions are name-based (`makeScopeExit`, `makeVisitor`, `WTF::switchOn`, `std::ranges`, etc.); “protected this” logic is intricate and may be fragile for new wrapper forms.
- Study notes: trivial lambda bodies are skipped entirely; explicit vs implicit capture wording is preserved in diagnostics; `this` capture checking depends on the enclosing method/ObjC self type tracked in `ClsType`.
