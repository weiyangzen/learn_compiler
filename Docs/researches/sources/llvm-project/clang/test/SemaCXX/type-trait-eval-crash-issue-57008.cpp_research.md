# Research: sources/llvm-project/clang/test/SemaCXX/type-trait-eval-crash-issue-57008.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/type-trait-eval-crash-issue-57008.cpp`
Purpose: regression that malformed type-trait variable template instantiation does not crash. Important symbols: `template<class... Ts> bool b = __is_constructible(Ts...);` and `bool x = b<>;`. Dependencies/integration: produces a normal builtin arity error plus instantiation note. Risks/study notes: crash-resistance only.
