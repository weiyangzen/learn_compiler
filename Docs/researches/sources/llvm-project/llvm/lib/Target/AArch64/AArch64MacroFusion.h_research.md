# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64MacroFusion.h

Source group: `group-006405-e3eedcee3c52`
Grouped report: `Docs/researches/groups/group-006405-e3eedcee3c52_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64MacroFusion.h`
- Purpose: declares the factory for the AArch64 macro-fusion DAG mutation.
- Important symbols/config: single API `createAArch64MacroFusionDAGMutation()`, with a note that callers must explicitly add the mutation to the scheduler setup.
- Dependencies: `MachineScheduler.h`.
- Integration role: public hook from target-machine scheduler construction into the fusion predicates defined in the `.cpp`.
- Risks: no logic here; effectiveness depends entirely on target-machine code actually installing the mutation, as the header comment notes.
- Study notes: use this file as the entrypoint name only; the fusion policy itself is entirely in `AArch64MacroFusion.cpp`.
