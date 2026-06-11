# Research: sources/llvm-project/clang/test/CodeGenHIP/hipspv-kernel.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenHIP/hipspv-kernel.cpp`
- Purpose: minimal HIP SPIR-V kernel signature test.
- Key items: `__global__ void foo(float *a, float b)`, check for `spir_kernel` with pointer in addrspace(1).
- Role/risk/study: tiny but useful baseline for kernel function ABI on SPIR-V HIP.
