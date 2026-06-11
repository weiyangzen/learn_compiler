# Research: sources/llvm-project/clang/test/CodeGenCXX/template-param-objects-address-space.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/template-param-objects-address-space.cpp`
C++20 structural NTTP object test for AMDGPU/SPIR-V default-address-space differences. The parameter object for `S{"hello world"}` must live in `addrspace(1)`, while user-facing pointers and calls may need `addrspacecast` into the default program address space. This is ABI/tooling relevant because a wrong address space on globals, return values, or callee signatures will break code generation downstream.
