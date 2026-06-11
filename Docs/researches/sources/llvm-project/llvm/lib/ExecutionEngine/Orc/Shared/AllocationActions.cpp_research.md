# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Shared/AllocationActions.cpp

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Shared/AllocationActions.cpp`
Purpose: shared helpers for running JITLink allocation finalization/deallocation action lists serialized as wrapper calls. `runFinalizeActions` executes finalize callbacks in order, accumulates deallocation callbacks, and rolls back via `runDeallocActions` on failure; `runDeallocActions` runs deallocators in reverse order. Dependencies are shared wrapper-function call types and LLVM `Error` composition. Risk/study note: reverse-order deallocation is intentional stack-like cleanup, and callers must clear or transfer action ownership correctly to avoid double execution.
