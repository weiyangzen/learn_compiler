# Research: sources/llvm-project/clang/test/Headers/amdgcn_openmp_device_math_constexpr.cpp

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/amdgcn_openmp_device_math_constexpr.cpp`
- Purpose: Tests constant-initialized globals under AMDGPU OpenMP device compilation for `<cmath>` APIs and confirms emitted global-init functions use device-safe math lowering.
- Notes: Globals like `constexpr_fabsf_f32`, `constexpr_sinf_f32`, `constexpr_fma_f32`, `constexpr_min_f32`, and `constexpr_fmin_f32` differentiate direct LLVM intrinsic lowering (`fabs`, `fma`, `minnum/maxnum`) from calls that still route through named functions (`fmin/fmax`); useful study point for which wrappers are constexpr-folded vs runtime-initialized.
