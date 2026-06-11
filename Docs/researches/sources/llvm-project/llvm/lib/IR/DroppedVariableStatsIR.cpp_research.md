# Research: sources/llvm-project/llvm/lib/IR/DroppedVariableStatsIR.cpp

Source group: `group-006349-846b3683606c`
Grouped report: `Docs/researches/groups/group-006349-846b3683606c_research.md`

## `sources/llvm-project/llvm/lib/IR/DroppedVariableStatsIR.cpp`
- Purpose: IR-level implementation of dropped-variable stats collection and pass-instrumentation registration.
- Important symbols: `unwrapIR<IRUnitT>` extracts `Module`/`Function` from `Any`; `runBeforePass` and `runAfterPass` snapshot and compare; `registerCallbacks` hooks into `PassInstrumentationCallbacks`.
- Dependencies/integration: depends on `InstIterator`, `Module`, `Function`, `PassInstrumentation`; iterates `instructions(Func)` and each instruction’s `DbgRecord` range, so it is built around the new debug-record model.
- Risks: callback sequencing matters because `setup`/`cleanup` is stack-based; if a pass is invalidated, cleanup relies on `registerAfterPassInvalidatedCallback`; module-level passes simply loop functions, so cost scales with full-module scans.
- Study notes: `visitEveryDebugRecord` looks specifically for `DbgVariableRecord`, not legacy debug intrinsics; this file is the concrete bridge from the generic stats engine to IR traversal.
