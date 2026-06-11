# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/ASTUtils.cpp

Source group: `group-004999-0fa1b85140d2`
Grouped report: `Docs/researches/groups/group-004999-0fa1b85140d2_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/ASTUtils.cpp`
- Purpose: shared AST heuristics for WebKit-specific lifetime/safety checkers, especially pointer-origin tracing and “safe argument” classification.
- Important symbols: `tryToFindPtrOrigin`, `isASafeCallArg`, `isNullPtr`, `isConstOwnerPtrMemberExpr`, `isExprToGetCheckedPtrCapableMember`, `isAllocInit`, `EnsureFunctionAnalysis::isACallToEnsureFn`.
- Dependencies: WebKit pointer semantics helpers from `PtrTypesSemantics.h`, many Clang AST node types across C++, ObjC, templates, and expression wrappers.
- Integration role: centralizes complex “peel through expression wrappers and safe transformations” logic so multiple WebKit checkers can reuse identical lifetime reasoning.
- Risks: several comments note heuristic behavior and false-negative risk, especially cast peeling and broad acceptance of unary operators; behavior is intentionally permissive to encode coding-guideline exceptions rather than formal ownership semantics.
- Study notes: `tryToFindPtrOrigin` is callback-driven and can either stop at the first safe/refcounted object or continue through safe-pointer wrappers; `EnsureFunctionAnalysis` caches per-callee results and only treats non-virtual member calls whose bodies return `nullptr` or const owner-pointer members as “ensure” functions.
