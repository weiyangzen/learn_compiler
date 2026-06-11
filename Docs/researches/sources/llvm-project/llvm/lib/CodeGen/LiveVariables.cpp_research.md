# Research: sources/llvm-project/llvm/lib/CodeGen/LiveVariables.cpp

Source group: `group-006286-448d244b8d63`
Grouped report: `Docs/researches/groups/group-006286-448d244b8d63_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/LiveVariables.cpp`
- Purpose: sparse machine-code live-variable analysis computing dead defs and killed uses for virtual regs and allocatable physical regs.
- Important symbols/configuration: new/legacy pass wrappers, `analyze`, `runOnBlock`, `runOnInstr`, `HandleVirtRegUse/Def`, `HandlePhysRegUse/Def/Kill`, `HandleRegMask`, `recomputeForSingleDefVirtReg`, `replaceKillInstruction`, `removeVirtualRegistersKilled`, `addNewBlock`, `isLiveOut`. `VarInfo` stores `AliveBlocks` and `Kills`.
- Dependencies: `MachineRegisterInfo`, SSA property for virtual regs, CFG depth-first traversal, target subregister/superregister relations, and unreachable-block elimination as a required legacy dependency.
- Integration role: older/lighter liveness analysis used for dead/kill flags and some local/global virtual-register facts. `LiveIntervals` still preserves/mentions it, though comments say that dependency should eventually disappear.
- Risks: mixed treatment of virtual and physical regs makes the implementation intricate. Physical-reg logic relies on block-local assumptions plus ad hoc handling of partial defs/uses, regmasks, and reserved regs. The file fatals if MIR is not SSA.
- Study notes: split the file mentally into two algorithms: sparse SSA propagation for vregs, and per-block local tracking tables (`PhysRegDef`, `PhysRegUse`, `DistanceMap`) for physregs.
