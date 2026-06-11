# Research: sources/llvm-project/clang/test/Headers/amdgcn_openmp_device_math.c

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/amdgcn_openmp_device_math.c`
- Purpose: OpenMP AMDGPU wrapper regression for `<math.h>/<cmath>` in both C and C++, checking that target-device math calls lower to OCML/LLVM IR with the expected AMDGPU local addrspace behavior.
- Notes: `test_math_f64`, `test_math_f32`, and `test_math_f32_suffix` show the key distinction: C unsuffixed float calls widen through `double` and call `__ocml_*_f64`, while C++ overload resolution and `sinf/cosf/fabsf/fmaf` stay in `f32`; risks are precision/lowering regressions and C vs C++ overload mismatches.
