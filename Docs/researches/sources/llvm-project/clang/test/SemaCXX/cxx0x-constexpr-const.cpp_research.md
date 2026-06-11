# Research: sources/llvm-project/clang/test/SemaCXX/cxx0x-constexpr-const.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx0x-constexpr-const.cpp`
Purpose: verifies that `constexpr` variables are still `const` objects and diagnose mutation. Key symbols are `constexpr int x = 1` and assignment `x = 2`. Dependencies are constant variable semantics plus ordinary function-to-pointer decay for `id`. Integration role: a minimal semantic sanity test for C++11 `constexpr` object rules. Study note: the file intentionally pairs the failing assignment with a valid function-pointer conversion so only the constness rule is under scrutiny.
