# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CheckerDocumentation.cpp

Source group: `group-004991-f297eea81c58`
Grouped report: `Docs/researches/groups/group-004991-f297eea81c58_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CheckerDocumentation.cpp`
- Purpose: documentation-only checker that enumerates nearly all checker callback kinds and their intended semantics for checker authors.
- Important symbols: `CheckerDocumentation` inherits a very broad `Checker<...>` specialization including AST, path-sensitive, event, `eval::Call`, and `eval::Assume` hooks; methods are mostly empty stubs with explanatory comments.
- Dependencies: core checker APIs (`Checker`, `CheckerManager`, `CheckerContext`, `BugType`) and callback-specific types such as `CallEvent`, `ObjCMethodCall`, `ExplodedGraph`, `SymbolReaper`.
- Integration role: registered by `registerCheckerDocumentationChecker()`, but `shouldRegister...()` returns `false`, so it is intentionally off and serves as in-tree reference material rather than active analysis.
- Risks: no runtime behavior, but comments can drift from actual analyzer semantics if callbacks evolve.
- Study notes: useful map of which callbacks are AST-only versus path-sensitive, and when to prefer `check::BranchCondition` over `check::BlockEntrance`, or `check::Pre/PostCall` over `eval::Call`.
