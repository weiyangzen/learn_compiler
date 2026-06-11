# Research: sources/llvm-project/clang/test/SemaCXX/decltype-overloaded-functions.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/decltype-overloaded-functions.cpp`
- Purpose: tests `decltype` on overloaded functions and on member overload sets.
- Important symbols: overloaded `f`, `decltype(f) a`, template `S<T> { decltype(T::f) *f; }`, and PR13978 definitions using decltype in out-of-class member declarations.
- Dependencies/configuration: C++11, `-verify`.
- Integration role: ensures unresolved overload sets are rejected in `decltype`, and that equivalent/non-equivalent dependent decltypes behave correctly in definitions.
- Risks/study notes: the main hazard is premature overload resolution or misclassification of function types.
