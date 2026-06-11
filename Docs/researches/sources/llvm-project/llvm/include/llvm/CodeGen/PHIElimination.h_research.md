# Research: sources/llvm-project/llvm/include/llvm/CodeGen/PHIElimination.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/PHIElimination.h`
- Purpose: declares the new-PM machine PHI elimination pass.
- Important symbols: `PHIEliminationPass::run`.
- Dependencies: `MachinePassManager.h`.
- Integration role: lowers machine SSA PHIs into copies, preparing for non-SSA phases such as register allocation.
- Risks: destructive SSA-lowering step, so pipeline order is critical.
- Study notes: pair with `PHIEliminationID` and legacy pass references in `Passes.h`.
