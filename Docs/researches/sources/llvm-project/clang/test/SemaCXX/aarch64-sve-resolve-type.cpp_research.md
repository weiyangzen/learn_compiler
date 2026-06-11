# Research: sources/llvm-project/clang/test/SemaCXX/aarch64-sve-resolve-type.cpp

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCXX/aarch64-sve-resolve-type.cpp`
No-diagnostics reduced case for dependent type resolution involving an SVE builtin type `__SVFloat32_t`, `decltype`, alias templates, and lambdas. It mainly protects template substitution and overload resolution in the presence of target-specific builtin vector types.
