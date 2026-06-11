# Research: sources/llvm-project/clang/test/SemaCXX/decltype-pr4444.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/decltype-pr4444.cpp`
- Purpose: simple regression for `decltype` in a dependent non-type-template-parameter expression.
- Important symbols: `TestStruct<T, t>::sum_type` as `decltype(t+2)`.
- Dependencies/configuration: C++11, `expected-no-diagnostics`.
- Integration role: confirms dependent arithmetic expression typing works in templates.
- Risks/study notes: minimal sanity test.
