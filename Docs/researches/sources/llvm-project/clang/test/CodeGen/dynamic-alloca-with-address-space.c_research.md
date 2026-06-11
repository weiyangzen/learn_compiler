# Research: sources/llvm-project/clang/test/CodeGen/dynamic-alloca-with-address-space.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/dynamic-alloca-with-address-space.c`
Purpose: checks builtin dynamic allocas on AMDGPU/OpenCL targets, especially addrspace(5) stack objects and pointer casts under language modes. Function `allocas` uses `__builtin_alloca*`; study note is CL1.2/2.0 alter whether explicit `addrspacecast` is needed.
