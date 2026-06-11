# Research: sources/llvm-project/clang/test/SemaCXX/offsetof-ucrt.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/offsetof-ucrt.cpp`
Validates `_CRT_USE_BUILTIN_OFFSETOF` predefinition only in MSVC-compatible modes and confirms the chosen `offsetof` macro path compiles. This is both preprocessing- and ABI-tooling-related because Windows CRT headers depend on this contract.
