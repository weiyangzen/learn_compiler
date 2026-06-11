# Research: sources/llvm-project/clang/test/OpenMP/amdgcn_target_codegen.cpp

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/amdgcn_target_codegen.cpp`
Purpose: verifies basic AMDGCN outlined kernel generation for `target` and `target simd` loops. Important symbols are `test_amdgcn_target_tid_threads()` and `..._simd()`; checks cover `__kmpc_target_init/deinit`, outlined function signatures, stack allocations in addrspace(5), and loop-shape differences between plain target and target-simd. Dependencies are OpenMP offload outlining, AMDGCN local address-space conventions, and SIMD loop lowering. Risk/study note: this is heavily structure-sensitive IR checking and will fail on small outlining changes.
