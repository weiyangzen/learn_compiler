# Research: sources/llvm-project/clang/test/Headers/nvptx_device_cmath_functions.c

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/nvptx_device_cmath_functions.c`
- Purpose: OpenMP NVPTX device-wrapper test for C `<math.h>`/`<stdlib.h>` calls inside `#pragma omp target`.
- Notes: `sqrt`, `pow`, `modf`, `fabs`, and `abs` must lower to `__nv_*` device functions; integration depends on `__clang_openmp_device_functions.h` plus the host IR handoff file.
