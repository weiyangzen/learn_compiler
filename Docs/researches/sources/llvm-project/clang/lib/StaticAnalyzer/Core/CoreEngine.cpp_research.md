# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/CoreEngine.cpp

Source group: `group-005001-55d3295de755`
Grouped report: `Docs/researches/groups/group-005001-55d3295de755_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/CoreEngine.cpp`
- Purpose: drives the path-sensitive worklist algorithm over CFG/program points, delegating semantic transfer to `ExprEngine`.
- Important symbols:
  - `generateWorkList`: selects exploration strategy from `AnalyzerOptions`.
  - `CoreEngine::ExecuteWorkList`: initializes root/start edge, processes STU worklist, optionally runs separate CTU worklist budget.
  - `dispatchWorkItem`: main program-point dispatcher.
  - CFG handlers: `HandleBlockEdge`, `HandleBlockEntrance`, `HandleBlockExit`, `HandleCallEnter`, `HandleBranch`, `HandleCleanupTemporaryBranch`, `HandleStaticInit`, `HandlePostStmt`, `HandleVirtualBaseBranch`.
  - node/worklist helpers: `makeNode`, `enqueueStmtNode`, `enqueueEndOfFunction`, `getCompletedIterationCount`.
  - `NodeBuilder::generateNode`: creates transitions while updating frontier bookkeeping.
- Dependencies: `ExprEngine`, `WorkList`, `ExplodedGraph`, CFG/AST program points, analyzer options, function summaries, time profiler.
- Integration role: core control-flow executor of the analyzer; it owns traversal order, step budgets, CFG progression, and end-of-path handling.
- Risks:
  - CTU step budget is derived from STU steps via percentage/minimum options; tuning mistakes can starve or flood imported analysis.
  - several CFG terminators are hardcoded by `StmtClass`; unsupported/new terminator kinds would trip `llvm_unreachable`.
  - entry-block assumptions are strict (`empty`, one successor).
- Study notes: separate “control” from “semantics”: `CoreEngine` decides where to go next; `ExprEngine` decides what states/transitions mean.
