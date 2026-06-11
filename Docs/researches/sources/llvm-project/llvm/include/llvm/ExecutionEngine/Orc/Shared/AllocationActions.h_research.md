# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Shared/AllocationActions.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Shared/AllocationActions.h`
Purpose: defines paired finalize/deallocation actions used during JITLink memory lifecycle management. Important symbols/config: `AllocActionCallPair`, `AllocActions`, `numDeallocActions`, `runFinalizeActions`, and `runDeallocActions` encode ordered finalize execution and reverse-order cleanup. Dependencies/integration: built on `WrapperFunctionCall` and SPS serialization so actions can cross executor boundaries. Risks/study notes: the ordering contract matters: finalize runs forward, dealloc runs reverse, and partial finalize failure must skip the failed action’s paired dealloc while unwinding already-completed steps.
