# Research: sources/llvm-project/clang/test/OpenMP/amdgcn_device_function_call.cpp

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/amdgcn_device_function_call.cpp`
Purpose: ensures math-library calls in OpenMP device code are not incorrectly folded to host builtins. Important symbols are `cosf` declared both inside and outside `declare target`, and `test_amdgcn_openmp_device(float)` which calls `cosf` on host and inside `#pragma omp target`; host IR should use `llvm.cos.f32`, device IR should not. Dependencies are builtin selection, declare-target handling, and host/device split codegen. Risk/study note: this protects against leaking host builtin assumptions into device compilation.
