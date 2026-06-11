# Research: sources/llvm-project/clang/include/clang/Analysis/FlowSensitive/DataflowAnalysisContext.h

Source group: `group-004779-434924535c50`
Grouped report: `Docs/researches/groups/group-004779-434924535c50_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/FlowSensitive/DataflowAnalysisContext.h`
- Purpose: shared analysis context owning solver, arena, stable storage, invariants, flow-condition definitions, modeled fields, and cached per-function CFGs.
- Important symbols/configuration: `Options` with context-sensitive analysis depth and `Logger`; APIs for stable storage locations, null pointers, invariants, flow-condition creation/join/fork/query, solver queries, modeled/synthetic fields, and logical-context import/export.
- Dependencies/integration/risks/study notes: central dependency for `Environment`; it maintains both semantic state (`FlowConditionConstraints`, deps, invariants) and structural state (`DeclToLoc`, `ExprToLoc`, `FunctionContexts`, `ModeledFields`); important invariants include deterministic synthetic-field callback behavior and “set before any record locations are created.”
