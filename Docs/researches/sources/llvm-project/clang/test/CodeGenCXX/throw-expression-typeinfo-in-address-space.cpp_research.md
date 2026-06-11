# Research: sources/llvm-project/clang/test/CodeGenCXX/throw-expression-typeinfo-in-address-space.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/throw-expression-typeinfo-in-address-space.cpp`
Checks address-space-correct declaration of `__cxa_throw` for AMDGPU/SPIR-V, specifically that the typeinfo pointer lives in `addrspace(1)` and the default-program-space variant differs on SPIR-V. This is ABI-relevant EH runtime plumbing.
