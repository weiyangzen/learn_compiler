# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Core.h

Source group: `group-006191-62c55a52dfc3`
Grouped report: `Docs/researches/groups/group-006191-62c55a52dfc3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Core.h`
This is the central ORC runtime API and state machine header: it defines lookup flags/types, resource tracking, materialization responsibilities, reexports, asynchronous queries, definition generators, `JITDylib`, `Platform`, materialization/lookup tasks, and `ExecutionSession`. Important symbols are numerous but the architectural spine is `ExecutionSession` + `JITDylib` + `MaterializationResponsibility`; dependencies include symbol/string/container types, EPC, wrapper-function utilities, waiting/dependency graph machinery, tasks, RTTI, and `JITLinkDylib`. Risks are correspondingly high: concurrency under the session lock, lifecycle transitions (`Open/Closing/Closed`), query/dependency bookkeeping, manual task dispatch, and correct failure propagation are all encoded here, so this file is the primary study target for ORC semantics.
