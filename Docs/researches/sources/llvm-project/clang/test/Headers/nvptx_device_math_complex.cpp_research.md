# Research: sources/llvm-project/clang/test/Headers/nvptx_device_math_complex.cpp

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/nvptx_device_math_complex.cpp`
- Purpose: C++ complex counterpart to the C test, plus template math calls on `std::complex`.
- Notes: Besides checking emitted `__mul*`/`__div*` helpers, it ensures no unexpected non-OpenMP declarations appear and that templated `std::sin/cos/exp/atan/acos` on complex types remain device-legal.
