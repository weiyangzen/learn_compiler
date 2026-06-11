# Research: sources/llvm-project/clang/test/CodeGen/ms_struct.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms_struct.c`
Purpose: minimal structural-layout sanity for `__ms_struct__`. `s1`, `s2`, and `s3` check padding insertion before `long long` and nested struct reuse in the emitted LLVM types. Integration role is baseline MS-struct IR shape; risk is accidentally using standard C layout.
