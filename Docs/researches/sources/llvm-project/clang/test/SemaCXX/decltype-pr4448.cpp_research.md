# Research: sources/llvm-project/clang/test/SemaCXX/decltype-pr4448.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/decltype-pr4448.cpp`
- Purpose: regression for using `decltype(t+2)` as a later non-type template parameter type.
- Important symbols: `Convoluted<T, t, v>` and instantiation with array pointer `test_array` plus `nullptr`.
- Dependencies/configuration: C++11, `expected-no-diagnostics`.
- Integration role: verifies pointer arithmetic/result typing in template parameter lists remains accepted.
- Risks/study notes: another narrow dependent-`decltype` template regression.
