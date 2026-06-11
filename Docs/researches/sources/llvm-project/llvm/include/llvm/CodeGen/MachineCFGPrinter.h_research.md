# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineCFGPrinter.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineCFGPrinter.h`
- Purpose: DOT graph printer support for machine CFGs plus a new-PM printer pass.
- Important symbols: `DOTMachineFuncInfo`, `GraphTraits<DOTMachineFuncInfo*>`, `DOTGraphTraits` node-label helpers, and `MachineCFGPrinterPass`.
- Dependencies/integration: reuses generic CFG printer infrastructure with `MachineFunction`, `MachineBasicBlock`, and `MachineInstr`.
- Risks/study notes: complete labels can strip comments via callback; this is visualization support, so any semantic fidelity depends on `MachineBasicBlock` printing behavior.
