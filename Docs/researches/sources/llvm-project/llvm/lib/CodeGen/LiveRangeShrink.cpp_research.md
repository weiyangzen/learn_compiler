# Research: sources/llvm-project/llvm/lib/CodeGen/LiveRangeShrink.cpp

Source group: `group-006286-448d244b8d63`
Grouped report: `Docs/researches/groups/group-006286-448d244b8d63_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/LiveRangeShrink.cpp`
- Purpose: local machine-function pass that hoists certain instructions within a basic block to reduce operand live ranges.
- Important symbols/configuration: `LiveRangeShrink::runOnMachineFunction`, `BuildInstOrderMap`, `FindDominatedInstruction`, `isCodeMotionBarrier`. Statistic: `NumInstrsHoistedToShrinkLiveRange`.
- Dependencies: uses `MachineRegisterInfo` one-use/one-def queries, `TargetInstrInfo::isCopyInstr`, and local block traversal only; it does not consult global liveness analyses.
- Integration role: a late/local heuristic cleanup pass that can reduce pressure before or around register allocation by bringing defs closer to consumers.
- Risks: deliberately conservative but still schedule-sensitive. The heuristic only supports one-def instructions, multiple specific use properties, same register-class matching, and barrier/order tracking; subtle motion bugs would show up as changed semantics within the block.
- Study notes: the important abstraction is `IOM` (“dominating order” inside the suffix of a block). The pass is local and heuristic, not a general scheduler.
