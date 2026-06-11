# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/InstructionSelect.h

Source group: `group-006171-92f6434b9da3`
Grouped report: `Docs/researches/groups/group-006171-92f6434b9da3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/InstructionSelect.h`
- Purpose: declares the `InstructionSelect` pass that converts legal, regbank-selected generic MIR into target instructions.
- Important symbols/configuration: requires `IsSSA`, `Legalized`, `RegBankSelected`; sets `Selected`; stores `InstructionSelector *ISel`, `GISelValueTracking *VT`, optional profile/frequency analyses, `OptLevel`; main entrypoints are `runOnMachineFunction`, `selectMachineFunction`, and `selectInstr`.
- Dependencies: depends on `MachineFunctionPass`, `InstructionSelector`, `GISelValueTracking`, and profile analyses.
- Integration role: pass-level driver around the target-provided selector, responsible for walking the machine function in the required order and enforcing pipeline preconditions/postconditions.
- Risks: postcondition is strict: no remaining pre-isel generic opcodes. Failures here typically mean target selector gaps or upstream legalization/regbank selection issues.
- Study notes: comments specify traversal strategy: post-order over blocks, reverse order within blocks. That ordering is part of the contract when reasoning about mutations during selection.
