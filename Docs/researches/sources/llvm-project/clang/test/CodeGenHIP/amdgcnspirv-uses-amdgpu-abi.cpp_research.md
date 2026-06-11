# Research: sources/llvm-project/clang/test/CodeGenHIP/amdgcnspirv-uses-amdgpu-abi.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenHIP/amdgcnspirv-uses-amdgpu-abi.cpp`
- Purpose: compares AMDGCN SPIR-V device ABI with native AMDGPU ABI for parameter and return lowering.
- Key items: many `__global__` kernels `k0`..`k7` and `__device__` functions `f0`..`f16`, covering scalars, transparent unions, single-element structs, byref aggregates, vectors, pointers, and sret returns.
- Role/risk/study: this is an ABI conformance matrix. Watch address space differences (`addrspace(2)/(4)/(5)`), byref lowering, and that SPIR-V path intentionally mirrors AMDGPU calling conventions.
