# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600TargetTransformInfo.h

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600TargetTransformInfo.h`
Purpose: declaration of the R600 TTI adapter. Important symbols: `R600TTIImpl`, stored `R600Subtarget*`, `TargetLowering*`, delegated `AMDGPUTTIImpl CommonTTI`, and overrides for vectorization legality/costing and loop preferences. Integration/risk: exposes only selected R600 overrides while falling back to `BasicTTIImplBase` and common AMDGPU logic; partial reduction cost is hard-invalidated.
