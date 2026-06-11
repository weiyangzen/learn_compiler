# Research: sources/llvm-project/llvm/lib/CodeGen/DeadMachineInstructionElim.cpp

Source group: `group-006276-61dee189d845`
Grouped report: `Docs/researches/groups/group-006276-61dee189d845_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/DeadMachineInstructionElim.cpp`
- Purpose: performs a simple machine-level dead instruction elimination pass by scanning blocks bottom-up with live physical-register tracking.
- Important symbols: `DeadMachineInstructionElimImpl::{runImpl,eliminateDeadMI}`, legacy `MachineFunctionPass`, and new-pass `DeadMachineInstructionElimPass`.
- Dependencies: `LiveRegUnits`, `MachineInstr::isDead`, post-order CFG traversal, pass registration utilities, and machine-function analysis preservation helpers.
- Integration role: runs after machine instructions exist, deleting trivially dead non-debug instructions and iterating again when PHI deletion may expose newly dead code in predecessor blocks.
- Risks: the pass is intentionally shallow; it relies on `MachineInstr::isDead` and live-reg tracking rather than deeper dataflow. Debug-value references are not fixed here and are deferred to later live debug variable analysis.
- Study notes: `NeedAnotherIteration` is driven only by deleted PHIs and predecessor revisiting, so the pass is optimized for cheap repeated cleanup rather than a full global fixed-point over all instructions.
