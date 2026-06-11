# Research: sources/llvm-project/clang/test/CodeGenHIP/amdgcnspirv-visibility.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenHIP/amdgcnspirv-visibility.cpp`
- Purpose: verifies visibility rules for HIP SPIR-V AMDGCN globals and kernels, especially hidden-to-protected upgrades.
- Key items: `__device__`/`__constant__` globals `c/g/e/h`, kernels `foo` and hidden `bar`, `-fapply-global-visibility-to-externs` with default/protected/hidden modes.
- Role/risk/study: integration point between Clang visibility flags and backend requirements for AMD GPU device linkage.
