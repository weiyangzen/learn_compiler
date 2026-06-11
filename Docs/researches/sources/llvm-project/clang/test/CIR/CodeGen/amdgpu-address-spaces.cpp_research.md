# Research: sources/llvm-project/clang/test/CIR/CodeGen/amdgpu-address-spaces.cpp

Source group: `group-005052-e6f12259ac37`
Grouped report: `Docs/researches/groups/group-005052-e6f12259ac37_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/amdgpu-address-spaces.cpp`
- Purpose: validates AMDGPU default global/constant address-space selection in non-OpenCL/HIP C++ mode.
- Key symbols: `globalVar`, `globalArray`, `staticGlobal`, `constGlobal`, `constArray`, `getStaticGlobal()`.
- Configuration: uses `-triple amdgcn-amd-amdhsa` and prints CIR before `cir-target-lowering` to compare language AS (`offload_*`) against target AS (`1`, `4`).
- Integration role: exercises `getGlobalVarAddressSpace` and target-lowering conversion for globals with different storage/constness.
- Risks/study notes: constant promotion is observable ABI/lowering behavior here; `extern const` is used specifically to force emission and avoid optimization removing the test subject.
