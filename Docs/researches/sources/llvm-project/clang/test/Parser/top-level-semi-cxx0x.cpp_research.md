# Research: sources/llvm-project/clang/test/Parser/top-level-semi-cxx0x.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/top-level-semi-cxx0x.cpp`
- Purpose: confirms extra top-level semicolons are acceptable in C++11 pedantic mode.
- Key details: contains ordinary function declarations/definitions plus lone semicolons at file and namespace scope with `expected-no-diagnostics`.
- Integration/risk/study notes: baseline top-level grammar allowance.
