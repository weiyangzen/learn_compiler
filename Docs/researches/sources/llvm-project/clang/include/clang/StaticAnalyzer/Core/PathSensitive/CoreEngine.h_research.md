# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/CoreEngine.h

Source group: `group-004815-a12c57d1864a`
Grouped report: `Docs/researches/groups/group-004815-a12c57d1864a_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/CoreEngine.h`
Purpose: CFG/worklist-driven engine that builds and advances the `ExplodedGraph` independently of expression semantics. Important pieces are `ExplodedGraph G`, primary/CTU `WorkList`s, `BlockCounter::Factory`, exhausted/aborted block tracking, dispatch handlers for block edges/branches/calls/statements, plus `NodeBuilderContext` and `NodeBuilder` helpers for node generation and frontier tracking. Integration role is the control-flow skeleton under `ExprEngine`; risks are path explosion, block-visit exhaustion heuristics, and the documented overuse/complexity of `NodeBuilder` as transitional infrastructure.
