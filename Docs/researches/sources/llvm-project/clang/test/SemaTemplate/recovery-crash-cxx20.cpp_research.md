# Research: sources/llvm-project/clang/test/SemaTemplate/recovery-crash-cxx20.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/recovery-crash-cxx20.cpp`
C++20 recovery tests for malformed template-id parsing in `decltype`/constexpr static initializers. `a<0>(0)` and `test<1>()` refer to non-templates and must diagnose cleanly while preserving inferred boolean/int behavior in later use. Integration role is crash prevention and parser recovery in newer grammar paths.
