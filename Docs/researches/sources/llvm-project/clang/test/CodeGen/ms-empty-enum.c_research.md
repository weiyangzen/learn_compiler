# Research: sources/llvm-project/clang/test/CodeGen/ms-empty-enum.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-empty-enum.c`
Purpose: verifies empty MS enums still lower as `i32` parameters. `typedef enum tag1 {} A;` and `empty_enum(A)` are checked on both x86 and x64 Windows. Integration role is enum underlying-type selection under `-fms-extensions`; risk is zero-sized or ill-typed lowering.
