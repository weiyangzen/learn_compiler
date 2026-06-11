# Research: sources/llvm-project/llvm/include/llvm/IR/DroppedVariableStatsIR.h

Source group: `group-006201-4a97a4694ce2`
Grouped report: `Docs/researches/groups/group-006201-4a97a4694ce2_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/DroppedVariableStatsIR.h`
Purpose: IR-specific implementation of dropped debug-variable statistics, wired into pass instrumentation callbacks.

Important symbols/configuration: `DroppedVariableStatsIR` adds `runBeforePass`, `runAfterPass`, `registerCallbacks`, function/module-specific runners, and IR overrides for iterating instructions and debug records. `unwrapIR(Any)` indicates pass instrumentation receives erased IR units and this class downcasts them.

Dependencies/integration: depends on `DroppedVariableStats`, `PassInstrumentationCallbacks`, `Function`, `Module`, `Any`, and `DILocation`. It is designed to observe pass execution rather than transform IR itself.

Risks: correctness depends on pass instrumentation boundaries matching the intended before/after snapshots. Module-level and function-level passes are both handled, so duplicated or mismatched reporting is a possible failure mode if callbacks are registered incorrectly.

Study notes: the split between “populate state” and “calculate/report” mirrors the base class design; this file is mostly the adapter layer for IR pass pipelines.
