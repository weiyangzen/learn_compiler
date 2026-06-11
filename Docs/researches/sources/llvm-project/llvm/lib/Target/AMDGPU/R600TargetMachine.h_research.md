# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600TargetMachine.h

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600TargetMachine.h`
Purpose: declaration of the R600 target machine. Important symbols: `SubtargetMap`, overrides for `createPassConfig`, `buildCodeGenPipeline`, `getSubtargetImpl`, `getTargetTransformInfo`, `createMachineFunctionInfo`, `createMachineScheduler`, and `isMachineVerifierClean() = false`. Integration/risk: the “verifier not clean” contract matches the structurizer comments and signals ongoing late-pipeline irregularities.
