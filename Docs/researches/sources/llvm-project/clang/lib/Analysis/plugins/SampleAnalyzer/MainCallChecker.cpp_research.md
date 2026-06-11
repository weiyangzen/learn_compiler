# Research: sources/llvm-project/clang/lib/Analysis/plugins/SampleAnalyzer/MainCallChecker.cpp

Source group: `group-004850-8a4d83f79201`
Grouped report: `Docs/researches/groups/group-004850-8a4d83f79201_research.md`

## `sources/llvm-project/clang/lib/Analysis/plugins/SampleAnalyzer/MainCallChecker.cpp`
Simple example plugin checker that reports calls to `main`.

Important symbols:
- `MainCallChecker : Checker<check::PreStmt<CallExpr>>`.
- `BugType BT{this, "call to main", "example analyzer plugin"}` defines the diagnostic category/text.
- `checkPreStmt(...)` resolves the callee to `FunctionDecl`, checks identifier `"main"`, generates an error node, and emits a `PathSensitiveBugReport`.
- `clang_registerCheckers(...)` registers `example.MainCallChecker`.
- `clang_analyzerAPIVersionString` exports ABI versioning.

Dependencies/integration:
- Uses path-sensitive analyzer reporting APIs and checker registry.
- Serves as a concrete plugin example for test coverage.

Risks/study notes:
- Only catches direct callee resolution via analyzer `SVal`; indirect/unresolved calls are ignored.
- It is intentionally trivial and diagnostic-focused.
