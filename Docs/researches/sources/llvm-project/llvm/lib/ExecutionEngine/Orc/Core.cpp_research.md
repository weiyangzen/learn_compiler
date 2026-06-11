# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Core.cpp

Source group: `group-006334-c5c339a9c33f`
Grouped report: `Docs/researches/groups/group-006334-c5c339a9c33f_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Core.cpp`
- Purpose: Implements the bulk of ORC’s core runtime model: `ExecutionSession`, `JITDylib`, resource trackers, asynchronous lookup/materialization, reexports, dependency tracking, symbol-state transitions, and task dispatch.
- Important symbols/configuration: `ResourceTracker` owns resource lifetimes; `AsynchronousSymbolQuery` tracks outstanding symbol resolutions; `ReExportsMaterializationUnit` resolves aliases without deadlocking on alias chains; `InProgressLookupState` plus `OL_applyQueryPhase1` / `OL_completeLookup` define the two-phase lookup algorithm; `WaitingOnGraph` integration in `OL_notifyEmitted` and `IL_emit` drives dependency-ready/failure propagation; `ExecutionSession::registerJITDispatchHandlers` binds tag symbols to executor-callable host handlers.
- Dependencies: Pulls in ORC symbol/materialization types, debug printers, `AbsoluteSymbols`, error classes, waiting-on graph logic, and executor process control. It coordinates most higher-level layers and plugins through `Platform`, `ResourceManager`, and task APIs.
- Integration role: This is the ORC state machine. Nearly every higher-level ORC component depends on these contracts for lookup, lazy dispatch, materialization ordering, failure propagation, and cleanup.
- Risks: Concurrency and lifecycle complexity are high. Correctness depends on session-lock discipline, query detach behavior, and careful transition between `NeverSearched`, `Materializing`, `Resolved`, `Emitted`, and `Ready`. Some error paths intentionally degrade into broad `FailedToMaterialize` or placeholder dependency errors.
- Study notes: Read in slices rather than linearly: `ExecutionSession::lookup*`, `JITDylib::define/replace/delegate/resolve/remove`, then `OL_notifyResolved` and `OL_notifyEmitted`. The two-phase lookup flow is the conceptual center of the file.
