# Research: sources/llvm-project/clang/test/Headers/nvptx_device_cmath_functions.cpp

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/nvptx_device_cmath_functions.cpp`
- Purpose: Same NVPTX OpenMP device-wrapper test in C++ mode with `<cmath>`/`<cstdlib>`.
- Notes: The C++ checks additionally expect `noundef`; study point is overload resolution through C++ wrappers still landing on CUDA device entry points.
