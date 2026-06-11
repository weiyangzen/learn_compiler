# Research: sources/llvm-project/clang/test/CodeGen/ms-align-tentative.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-align-tentative.c`
Purpose: validates `__declspec(align)` on tentative definitions, typedef-based declarations, redeclarations, and nested structs under MS compatibility. Important symbols are `x`, `y`, `z`, `redef`, `S`, `Wrap`, `s`, `w`. Integration role is global alignment resolution; risk is losing maximum alignment across redeclarations or nested aggregate propagation.
