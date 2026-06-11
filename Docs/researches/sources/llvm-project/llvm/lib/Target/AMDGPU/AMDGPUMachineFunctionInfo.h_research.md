# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMachineFunctionInfo.h

Source group: `group-006438-ba897a616267`
Grouped report: `Docs/researches/groups/group-006438-ba897a616267_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMachineFunctionInfo.h`
- Purpose: declares AMDGPU machine-function state used across instruction selection and later backend stages.
- Key symbols/deps/integration: fields for `ExplicitKernArgSize`, LDS/GDS sizes, `DynLDSAlign`, named barriers, entry/module-entry/chain flags, and performance hints; public API exposes LDS allocation, dynamic LDS toggles, and metadata decoders.
- Risks/study notes: many invariants are implicit from the `.cpp` implementation, especially around LDS absolute addresses and dynamic LDS alignment; consumers need to respect address-space distinctions.
