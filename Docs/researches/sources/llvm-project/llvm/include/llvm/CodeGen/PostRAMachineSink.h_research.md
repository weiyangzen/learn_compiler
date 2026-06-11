# Research: sources/llvm-project/llvm/include/llvm/CodeGen/PostRAMachineSink.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/PostRAMachineSink.h`
- Purpose: declares post-RA machine sinking pass.
- Important symbols: `PostRAMachineSinkingPass::run`, `getRequiredProperties()` returning `NoVRegs`.
- Dependencies: `MachinePassManager.h`.
- Integration role: move/copy sinking after physical register assignment.
- Risks: post-RA motion is more constrained; no-vreg property is explicit.
- Study notes: compare with `MachineSink.h` for the pre-RA/new-PM variant.
