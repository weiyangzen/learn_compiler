# Research: sources/llvm-project/clang/test/Headers/openmp_device_math_isnan.cpp

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/openmp_device_math_isnan.cpp`
- Purpose: Cross-backend OpenMP device test for `std::isnan` result shape and lowering under normal vs fast-math conditions.
- Notes: The file distinguishes backends and return conventions: NVPTX uses `__nv_isnan*` returning `i32`, SPIR-V may return `i1` or `i32` via named helpers, and AMDGPU may lower safely to `llvm.is.fpclass` or transform through integer comparisons under fast math; this is a subtle wrapper/semantic contract test.
