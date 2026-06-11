# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/Environment.h

Source group: `group-004815-a12c57d1864a`
Grouped report: `Docs/researches/groups/group-004815-a12c57d1864a_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/Environment.h`
Purpose: immutable mapping from `(Expr, StackFrame)` to `SVal`, representing expression bindings in a path-sensitive environment. Important symbols are `EnvironmentEntry`, `Environment::getSVal/lookupExpr/printJson`, and `EnvironmentManager::{bindExpr, removeDeadBindings}` built on `llvm::ImmutableMap`. Integration role is one component of `ProgramState`, especially for context-sensitive expression results; risk is stale binding retention without correct dead-symbol cleanup, which is why `removeDeadBindings()` participates in GC.
