# Research: sources/llvm-project/llvm/lib/MCA/Stages/InOrderIssueStage.cpp

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/MCA/Stages/InOrderIssueStage.cpp`
- Purpose: implements the in-order pipeline backend, combining register hazards, resource hazards, LSU ordering, custom hazards, bandwidth carryover, and retirement.
- Important symbols: `StallInfo`, `canExecute`, `tryIssue`, `updateIssuedInst`, `updateCarriedOver`, `retireInstruction`, `cycleStart`, `cycleEnd`.
- Dependencies/integration: uses `RegisterFile`, `ResourceManager`, `CustomBehaviour`, `LSUnitBase`, and `Instruction` state transitions directly instead of a separate scheduler/RCU.
- Risks/study notes: this file encodes most in-order policy. `LastWriteBackCycle` enforces ordered writeback for instructions without `RetireOOO`. `CarryOver` handles multi-uop instructions crossing issue-width boundaries. Custom hazards are only visible here in this subset.
