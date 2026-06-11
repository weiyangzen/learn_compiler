# Research: sources/llvm-project/llvm/include/llvm/CodeGen/DetectDeadLanes.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/DetectDeadLanes.h`
- Purpose: analysis/pass for tracking subregister lane definitions/uses across COPY-like MIR so dead defs and undefined lane uses can be marked correctly.
- Important symbols: `DeadLaneDetector::VRegInfo` stores `UsedLanes` and `DefinedLanes`; transfer helpers propagate lane masks through operands and COPY-like instructions; `DefinedByCopy` tracks vregs produced by `lowersToCopies()==true` instructions.
- Dependencies/integration: uses `MachineRegisterInfo`, `TargetRegisterInfo`, `LaneBitmask`, `MachineInstr`, `MachineOperand`; `DetectDeadLanesPass` is a required machine pass.
- Risks/study notes: correctness depends on target lane masks and COPY-lowering semantics; worklist propagation and subregister translation are the key logic to inspect in the `.cpp`; undefined/partially-defined lane bugs here can cascade into miscompiles or missed dead-code markings.
