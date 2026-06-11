# Research: sources/llvm-project/clang/include/clang/Analysis/Analyses/Consumed.h

Source group: `group-004777-cfc9cd97ed61`
Grouped report: `Docs/researches/groups/group-004777-cfc9cd97ed61_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/Consumed.h`
- Purpose: intra-procedural typestate/consumed-state analysis for uniqueness/linear-style ownership properties.
- Important symbols:
  - State model: `ConsumedState` (`CS_None`, `CS_Unknown`, `CS_Unconsumed`, `CS_Consumed`).
  - Reporting API: `ConsumedWarningsHandlerBase`.
  - Dataflow state: `ConsumedStateMap` tracking states for `VarDecl` and `CXXBindTemporaryExpr`, reachability, and branch source.
  - CFG bookkeeping: `ConsumedBlockInfo`.
  - Driver: `ConsumedAnalyzer::run`, with `ExpectedReturnState`.
- Dependencies: CFG infrastructure, diagnostics types, LLVM containers, `PostOrderCFGView`.
- Integration role: a custom dataflow framework layered over Clang CFG; warnings handler decouples the analysis from front-end diagnostics.
- Risks / subtle points:
  - `ConsumedStateMap` copy assignment is deleted, implying move/ownership patterns matter in implementation.
  - Loop handling is specialized (`intersectAtLoopHead`, mismatch warning), so loop joins are semantically important and potentially a source of false positives/negatives.
  - Reachability is embedded in the state map, meaning transfer and merge logic must account for unreachable blocks explicitly.
- Study notes: understand this as a classic forward typestate analysis with custom loop/backedge bookkeeping rather than generic dataflow framework usage.
