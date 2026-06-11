# Research: sources/llvm-project/llvm/include/llvm/MCA/Stages/DispatchStage.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/MCA/Stages/DispatchStage.h`
Purpose: models decode/rename/dispatch into the out-of-order backend. Important symbols: dispatch-width accounting (`DispatchWidth`, `AvailableEntries`, `CarryOver`, `CarriedOver`), dependencies on `RetireControlUnit` and `RegisterFile`, and checks for RCU/PRF availability before actual `dispatch`. Dependencies: MC subtarget/register info, `RegisterFile`, `RetireControlUnit`, `Instruction`, `Stage`. Integration role: bridges fetched instructions into scheduler-visible state, emits dispatch events with physical-register usage and possibly multi-cycle uop splits. Risks/study notes: instructions wider than dispatch width are deliberately carried over across cycles, so downstream listeners must handle multiple dispatch events for one instruction.
