# Research: sources/llvm-project/clang/lib/Analysis/FlowSensitive/DataflowAnalysisContext.cpp

Source group: `group-004845-9ffad46dea06`
Grouped report: `Docs/researches/groups/group-004845-9ffad46dea06_research.md`

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/DataflowAnalysisContext.cpp`
- Purpose: owns shared symbolic/dataflow state for analyses, including modeled fields, stable storage locations, flow-condition formulas, solver interaction, logging, and cached `AdornedCFG`s.
- Important symbols: modeled-field management via `computeModeledFields()` / `getModeledFields()` / `addModeledFields()`; storage-location factories such as `createStorageLocation()`, `createRecordStorageLocation()`, and stable-location getters for decls/exprs; flow-condition API via `addInvariant()`, `addFlowConditionConstraint()`, `forkFlowCondition()`, `joinFlowConditions()`, `flowConditionImplies()`, `flowConditionAllows()`, `equivalentFormulas()`, and dependency traversal helpers; `exportLogicalContext()` / `initLogicalContext()` serialize logical state shape; `getAdornedCFG()` caches per-function CFGs.
- Dependencies and integration: depends on `ASTOps`, `Formula`, `Logger`, `SimplifyConstraints`, `Value`, `AdornedCFG`, LLVM command-line support, filesystem utilities, and a pluggable `Solver`.
- Configuration: hidden command-line option `-dataflow-log` enables textual stderr logging or HTML-per-function logs in a directory; context-sensitive mode broadens modeled fields because allocations and field accesses can cross function boundaries.
- Risks: solver reasoning depends on incremental formula construction quality; modeled-field filtering can trade precision for performance; `getAdornedCFG()` asserts successful CFG build rather than propagating build errors; logging path creation and file output are best-effort.
- Study notes: this is the control center of the flow-sensitive framework; the most important conceptual split is between concrete storage-location graphs and symbolic flow-condition formulas.
