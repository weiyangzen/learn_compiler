# Research: sources/llvm-project/llvm/lib/CodeGen/MachineLoopUtils.cpp

Source group: `group-006291-0e17ddb93ea9`
Grouped report: `Docs/researches/groups/group-006291-0e17ddb93ea9_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineLoopUtils.cpp`
- Purpose: loop transformation helper for peeling a single-block loop either from the front or back by cloning the block and rewiring SSA/CFG edges.
- Important symbols/configuration: internal `findEquivalentInstruction`; exported `PeelSingleBlockLoop`; direction enum use via `LPD_Front`/`LPD_Back`.
- Dependencies: uses `MachineFunction`, `MachineBasicBlock`, `MachineRegisterInfo`, and `TargetInstrInfo`. It clones instructions with `CloneMachineInstr`, creates new virtual registers, rewrites PHIs, and rebuilds branches with target hooks.
- Integration role: utility for machine loop transforms needing structural peeling after lowering, when both CFG and MIR SSA-like virtual-register relationships must be preserved.
- Risks: assumes a very specific loop shape (single block, identifiable preheader/exit, analyzable branches); PHI handling is positional and tailored to two incoming values; physical registers are not remapped, so semantics rely on cloned code being valid as-is.
- Study notes: follow the dataflow remap first, then PHI surgery, then CFG rewiring. The front-peel vs back-peel cases differ mainly in who keeps the initial value versus the loop-carried value.
