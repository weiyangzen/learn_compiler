# Research: sources/llvm-project/clang/test/SemaCXX/template-instantiation.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/template-instantiation.cpp`
Purpose: regression that templated lambdas/functions with attributes instantiate cleanly. Important symbols: `GH76521::foo<T>()` containing lambda `[]() __attribute__((preserve_most)) {}` and call from `bar()`. Dependencies/integration: `expected-no-diagnostics`; checks attribute-bearing lambda call operators survive template instantiation. Risks/study notes: very narrow “should compile” test.
