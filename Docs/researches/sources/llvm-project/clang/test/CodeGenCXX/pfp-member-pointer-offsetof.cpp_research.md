# Research: sources/llvm-project/clang/test/CodeGenCXX/pfp-member-pointer-offsetof.cpp

Source group: `group-005792-b49292ce8be9`
Grouped report: `Docs/researches/groups/group-005792-b49292ce8be9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pfp-member-pointer-offsetof.cpp`
Purpose: confirms member-pointer expressions and `__builtin_offsetof` still materialize deactivation-symbol aliases for protected fields. Important symbols: protected struct `S`, `&S::ptr1`, `offsetof(S, ptr2)`, and aliases `@__pfp_ds__ZTS1S.ptr*`. Dependencies/integration: runs with and without the new constant interpreter. Risks/study notes: mostly metadata/symbol-generation coverage rather than runtime instrumentation.
