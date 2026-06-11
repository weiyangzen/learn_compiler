# Research: sources/llvm-project/clang/test/Headers/nvptx_device_math_sincos.cpp

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/nvptx_device_math_sincos.cpp`
- Purpose: Similar wrapper test for `sincos/sincosf`, including a local inline float overload that forwards to `sincosf`.
- Notes: This is a good study example of user-defined overloads coexisting with wrapper substitution; every path must still end at `__nv_sincos`/`__nv_sincosf`.
