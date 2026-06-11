# Research: sources/llvm-project/llvm/include/llvm/CodeGen/LivePhysRegs.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/LivePhysRegs.h`
- Purpose: lightweight ad-hoc physical-register liveness tracker, mainly for backward/forward walks after regalloc, with subregister-aware semantics stored in a `SparseSet`.
- Important API: `addReg`, `removeReg`, `removeRegsInMask`, `removeDefs`, `addUses`, `stepBackward`, `stepForward`, `addLiveIns/Outs`, plus helpers like `computeLiveIns`, `recomputeLivenessFlags`, `fullyRecomputeLiveIns`.
- Dependencies/integration: relies on `TargetRegisterInfo`, `MachineInstr`, `MachineBasicBlock`, and block live-in metadata; used where full `LiveIntervals` is too heavy.
- Risks/study notes: `stepForward` explicitly depends on accurate kill flags and is “not recommended”; constant physregs are ignored; `contains` does not mean all aliases are free, so availability queries should use `available`.
