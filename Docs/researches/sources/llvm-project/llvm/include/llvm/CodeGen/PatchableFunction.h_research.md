# Research: sources/llvm-project/llvm/include/llvm/CodeGen/PatchableFunction.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/PatchableFunction.h`
- Purpose: declares machine pass implementing patchable-function support.
- Important symbols: `PatchableFunctionPass::run`, `getRequiredProperties()` returning `NoVRegs`.
- Dependencies: `MachinePassManager.h`.
- Integration role: post-regalloc machine pass enforcing patchable-function ABI/instrumentation requirements.
- Risks: explicit `NoVRegs` requirement makes pipeline placement strict.
- Study notes: property requirement is the main visible contract.
