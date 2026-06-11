# Research: sources/llvm-project/clang/test/SemaCXX/cxx2b-overloaded-operator.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2b-overloaded-operator.cpp`
- Purpose: positive and negative coverage for C++23 multi-argument `operator[]`.
- Important symbols: zero-arg, one-arg, two-arg, defaulted-arg, variadic, and ambiguous `operator[]` overloads; template `T1<T...>` and generic `T2`.
- Dependencies/configuration: `-std=c++23`, `-verify`.
- Integration role: ensures parser and overload resolution treat `a[]`, `a[1]`, and `a[1,2]` as invoking overloaded subscript rather than comma-expression fallback, while preserving built-in array rules.
- Risks/study notes: `test_packs` is useful because it contrasts overloaded `[]` pack expansion with built-in array subscript errors.
