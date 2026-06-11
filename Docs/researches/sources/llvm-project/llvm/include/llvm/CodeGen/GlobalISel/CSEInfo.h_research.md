# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/CSEInfo.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/CSEInfo.h`
- Purpose: provides GlobalISel common-subexpression-elimination analysis and support infrastructure for continuous/lazy CSE during MIR construction and mutation.
- Important symbols: `UniqueMachineInstr` profiles `MachineInstr`s into a `FoldingSet`; `CSEConfigFull`/`CSEConfigConstantOnly` customize which opcodes are CSEable; `GISelCSEInfo` tracks a `CSEMap`, temp instructions, MI-to-unique-node cache, and implements `GISelChangeObserver`; wrappers exist for lazy analysis use in both new and legacy PM.
- Dependencies/integration: depends on GlobalISel observers/worklists, `MachineRegisterInfo`, target optimization level (`getStandardCSEConfigForOpt`), and pass-manager wrappers.
- Risks/study notes: API explicitly cannot automatically track arbitrary instruction mutation; incomplete instructions are lazily recorded; correctness hinges on invalidating/reprofiling mutated MIs and same-MBB restrictions when reusing expressions.
