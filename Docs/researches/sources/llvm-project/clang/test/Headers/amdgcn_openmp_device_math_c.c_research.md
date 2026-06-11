# Research: sources/llvm-project/clang/test/Headers/amdgcn_openmp_device_math_c.c

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/amdgcn_openmp_device_math_c.c`
- Purpose: Verifies integer `abs/labs/llabs` handling for AMDGPU OpenMP device code in C, using the OpenMP device wrapper path plus HIP runtime wrapper.
- Notes: `test_math_int`, `test_math_long`, and `test_math_long_long` expect inline sign-bit arithmetic rather than external libc calls; this is ABI-relevant because it proves device-safe lowering for integer math without host-library linkage.
