# Research: sources/llvm-project/clang/test/Headers/nvptx_device_math_functions.c

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/nvptx_device_math_functions.c`
- Purpose: Combined C and C++ wrapper coverage for common device math functions on NVPTX.
- Notes: Similar to the earlier `cmath` tests, but explicitly compares C vs C++ IR signatures via `CHECK-C` and `CHECK-CXX`; useful when auditing wrapper ABI differences between languages.
