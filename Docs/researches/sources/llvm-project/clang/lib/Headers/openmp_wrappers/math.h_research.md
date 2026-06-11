# Research: sources/llvm-project/clang/lib/Headers/openmp_wrappers/math.h

Source group: `group-004939-8b3a48c01af8`
Grouped report: `Docs/researches/groups/group-004939-8b3a48c01af8_research.md`

## `sources/llvm-project/clang/lib/Headers/openmp_wrappers/math.h`
Purpose: OpenMP overlay for `<math.h>` that forces `<cmath>` first in C++ to break declaration-order problems with device overlays, then layers in target math wrappers. Important symbols are the `_OPENMP` check, the early C++ `<cmath>` include, and the `declare variant` regions that expose `__clang_cuda_math.h`, `__clang_hip_math.h`, or `__clang_spirv_math.h` under `__OPENMP_*`/`__CUDA__` macros. Dependencies include the host `<math.h>`, `<limits.h>`, and `<stdlib.h>` because downstream device headers need integer limits and `abs`. Integration role is central: other OpenMP wrapper headers rely on scalar math functions being visible through this interception path. Risk/study note: the NVPTX variant is unconditional apart from the OpenMP variant match, unlike AMDGCN/SPIR-V which are also preprocessor-guarded.
