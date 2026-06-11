# Research: sources/llvm-project/clang/test/CodeGen/ms-anonymous-struct.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-anonymous-struct.c`
Purpose: regression for MS anonymous struct/typedef member injection. `nested2` embeds `NESTED1` anonymously and `test` embeds `nested2` anonymously; `foo` and `foo2` verify direct field access lowers through the correct GEP chain. Integration role is C/MS extension field lookup plus IRGen; risk is wrong field path or pointer-member access.
