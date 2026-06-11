# Research: sources/llvm-project/clang/test/Headers/nvptx_device_math_modf.cpp

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/nvptx_device_math_modf.cpp`
- Purpose: Tests that both templated `std::modf` and plain `modf/modff` inside OpenMP target regions lower to CUDA device functions, not host overloads.
- Notes: The FileCheck specifically rejects mangled `modf` wrappers and wants `__nv_modf`/`__nv_modff`; this is a useful overload-resolution study case.
