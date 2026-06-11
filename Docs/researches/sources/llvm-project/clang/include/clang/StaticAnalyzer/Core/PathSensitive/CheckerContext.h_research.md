# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/CheckerContext.h

Source group: `group-004815-a12c57d1864a`
Grouped report: `Docs/researches/groups/group-004815-a12c57d1864a_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/CheckerContext.h`
Purpose: checker-facing façade over `ExprEngine` state, graph transition building, diagnostics, and convenience queries. Important APIs include accessors for managers/builders/state, `addTransition`, `generate{Sink,ErrorNode,NonFatalErrorNode}`, `emitReport`, `getNoteTag` overloads, and helpers like `getLocationRegionIfPostStore()` and C-library detection. Integration role is the main mutation/reporting interface for path-sensitive checkers; risks are easy misuse of unchanged-state transitions, dependence on tagged `ProgramPoint`s, and sink generation semantics that directly affect exploration termination.
