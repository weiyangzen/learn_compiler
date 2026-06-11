# Research: sources/llvm-project/clang/test/SemaCXX/subst-restrict.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/subst-restrict.cpp`
Purpose: verifies substitution involving `__restrict` does not alter references or function types incorrectly. Important symbols: `add_restrict<T>::type`, `is_same`, and the two `static_assert`s on `int & __restrict` and `int()`. Dependencies/integration: compile-only trait check; ensures the type system normalizes/ignores `restrict` where required. Risks/study notes: good tiny regression test for qualifier propagation edge cases.
