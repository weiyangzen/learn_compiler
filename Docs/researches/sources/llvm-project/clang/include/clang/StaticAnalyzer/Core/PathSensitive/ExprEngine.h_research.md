# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/ExprEngine.h

Source group: `group-004815-a12c57d1864a`
Grouped report: `Docs/researches/groups/group-004815-a12c57d1864a_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/ExprEngine.h`
Purpose: high-level path-sensitive execution engine that maps CFG events/statements/calls into state transitions and checker callbacks on top of `CoreEngine`. Important areas are ownership of `ProgramStateManager`, `SValBuilder`, `BugReporter`, CTU/inlining policy, huge `Visit*` transfer-function surface, construction/destruction tracking helpers, call evaluation/invalidation, dead-symbol cleanup, and array/temporary/object-under-construction state traits. Integration role is the analyzer’s semantic heart tying AST, CFG, calls, state, and diagnostics together; main risks are complexity and policy sensitivity around inlining, CTU bifurcation, object construction modeling, and escape/invalidation correctness.
