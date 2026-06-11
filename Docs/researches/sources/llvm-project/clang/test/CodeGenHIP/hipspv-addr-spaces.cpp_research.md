# Research: sources/llvm-project/clang/test/CodeGenHIP/hipspv-addr-spaces.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenHIP/hipspv-addr-spaces.cpp`
- Purpose: checks HIP SPIR-V address-space mapping for globals, shared/constant memory, literals, and pointers.
- Key items: `__device__ d`, `__constant__ c`, `__shared__ s`, struct `foo_t`, functions `bar`, `baz_d/c/s`, `quz`.
- Role/risk/study: useful address-space cheat sheet: device/constant literals live in addrspace(1), shared in addrspace(3), generic pointer-facing API in addrspace(4).
