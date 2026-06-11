# Research: sources/llvm-project/clang/test/Modules/visibility-in-instantiation.cpp

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/visibility-in-instantiation.cpp`
- Purpose: checks that hidden module imports can still participate in template instantiation and ADL inside an exported definition, while remaining unusable directly from outside.
- Important symbols/configuration: module `M.B` supplies `ST<T, U=void>`, module `M.C` supplies `foo(X<int>)`, module `N` defines `X<U>::f<T>()` calling both; downstream `g()` can call `X<int>().f<int>()` but not `ST<int>::f()` or `foo(X<int>())`.
- Dependencies/integration: uses inline module builds `M` and `N`.
- Risks/study notes: strong example of “definition-time visibility vs user-time visibility”; regressions here usually mean Clang loses lookup context during template instantiation.
