# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/Environment.cpp

Source group: `group-005001-55d3295de755`
Grouped report: `Docs/researches/groups/group-005001-55d3295de755_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/Environment.cpp`
- Purpose: implements expression-value environment storage for program states, including transparent-expression canonicalization and dead-binding cleanup.
- Important symbols:
  - `ignoreTransparentExprs`: strips parens plus wrappers like `OpaqueValueExpr`, `ExprWithCleanups`, `ConstantExpr`, `CXXBindTemporaryExpr`, `SubstNonTypeTemplateParmExpr`.
  - `EnvironmentEntry`: key is `(normalized Expr*, StackFrame*)`.
  - `Environment::lookupExpr`, `Environment::getSVal`: returns constants directly for many literal/trait expression kinds, otherwise looks up bindings.
  - `EnvironmentManager::bindExpr`: adds/removes expr bindings; `Invalidate` controls unknown-value removal.
  - `EnvironmentManager::removeDeadBindings`: rebuilds the environment with only live block-expression bindings and marks reachable symbols live.
  - `Environment::printJson`: structured debugger dump grouped by location context.
- Dependencies: AST expressions/statements, `AnalysisDeclContext`, `ProgramState`, `SValBuilder`, `SymbolReaper`, `ScanReachableSymbols`.
- Integration role: one of the core `ProgramState` components, tracking symbolic values of expressions across CFG execution.
- Risks:
  - canonicalization is recursive and assumes the listed wrappers are exhaustive; missed transparent wrappers could fragment bindings.
  - dead-binding removal intentionally reconstructs the whole map, so performance depends on environment size.
- Study notes: the environment is keyed by stack frame, not just expression pointer, which is essential for inlined calls and recursion.
