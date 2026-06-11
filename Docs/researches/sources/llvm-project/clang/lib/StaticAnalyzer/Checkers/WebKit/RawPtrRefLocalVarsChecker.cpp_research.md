# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/RawPtrRefLocalVarsChecker.cpp

Source group: `group-004999-0fa1b85140d2`
Grouped report: `Docs/researches/groups/group-004999-0fa1b85140d2_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/RawPtrRefLocalVarsChecker.cpp`
- Purpose: framework plus three concrete checkers that flag unsafe local/global/static raw pointer/reference variables and assignments unless their origins are provably backed by safe owners/guards.
- Important symbols: abstract `RawPtrRefLocalVarsChecker`, `visitVarDecl`, `shouldSkipVarDecl`, `reportBug`; guard-analysis helpers `GuardianVisitor`, `isGuardedScopeEmbeddedInGuardianScope`, `isRefcountedStringsHack`; concrete subclasses for uncounted/unchecked/unretained.
- Dependencies: `ASTUtils`, `EnsureFunctionAnalysis`, `PtrTypesSemantics`, optional `RetainTypeChecker`, `DynamicRecursiveASTVisitor`.
- Integration role: scans declarations and assignment LHSs, but prunes traversal through trivial control-flow regions using `TrivialFunctionAnalysis` to focus on meaningful scopes.
- Risks: guardian inference is scope- and mutation-based, not alias-aware; the string hack is explicitly ad hoc; origin safety relies on callback heuristics shared with other WebKit checkers.
- Study notes: parameters are treated specially in reports (“assignment to parameter”); safe origins include `this`, `nullptr`, integers, const owner members, ensure-functions, guarded locals, and parameters.
