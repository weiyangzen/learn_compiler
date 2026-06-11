# Research: sources/llvm-project/llvm/lib/MCA/HardwareUnits/LSUnit.cpp

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/MCA/HardwareUnits/LSUnit.cpp`
- Purpose: models load/store queue capacity and memory-ordering groups for llvm-mca’s LSU.
- Important symbols: `LSUnitBase` constructor derives queue sizes from `MCExtraProcessorInfo`; `LSUnit::dispatch` builds `MemoryGroup` dependencies; `isAvailable`, `onInstructionRetired`, `onInstructionExecuted`, `cycleEvent`.
- Dependencies/integration: consumes `Instruction` memory flags (`mayLoad`, `mayStore`, load/store barriers, `LSUTokenID`), feeds scheduler readiness and memory critical-dependency tracking.
- Risks/study notes: ordering rules are encoded by mutable group IDs (`CurrentLoadGroupID`, `CurrentStoreGroupID`, barrier variants) and `assumeNoAlias()`. Correctness depends on `Instruction` carrying an LSU token and being erased from `Groups` only once fully executed. Queue sizing falls back to processor-model buffers if user sizes are zero.
