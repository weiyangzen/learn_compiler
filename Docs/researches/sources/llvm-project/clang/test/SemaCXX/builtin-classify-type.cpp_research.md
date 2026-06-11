# Research: sources/llvm-project/clang/test/SemaCXX/builtin-classify-type.cpp

Source group: `group-006063-8554e8880875`
Grouped report: `Docs/researches/groups/group-006063-8554e8880875_research.md`

## `sources/llvm-project/clang/test/SemaCXX/builtin-classify-type.cpp`
Purpose: GCC-compatibility test for `__builtin_classify_type` across many categories: scalars, refs, member pointers, records/unions, arrays/strings, blocks, vectors, atomics, complex, and `_BitInt`. Integration role is builtin semantic classification; overloaded function/member ambiguity is a key risk case.
