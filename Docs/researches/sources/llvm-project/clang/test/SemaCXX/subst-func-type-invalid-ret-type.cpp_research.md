# Research: sources/llvm-project/clang/test/SemaCXX/subst-func-type-invalid-ret-type.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/subst-func-type-invalid-ret-type.cpp`
Purpose: regression test that substitution failure on an invalid lambda return type yields a normal error instead of crashing. Important symbols: `declval`, `Call(T) -> decltype(declval<T>()(0))`, `Status`, and lambda `[](auto x) -> Status() {}`. Dependencies/integration: uses template return-type substitution and malformed function-return syntax to force an error path. Risks/study notes: the semantic result is less important than the “do not crash” property.
