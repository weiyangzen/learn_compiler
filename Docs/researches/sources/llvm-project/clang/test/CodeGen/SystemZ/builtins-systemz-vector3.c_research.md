# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector3.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector3.c`
Purpose: Positive z15 vector3 codegen coverage. Important symbols are `test_integer` for `vsld/vsrd` and `test_string` for the new `vstrs*` string-search builtins returning `{vector, cc}` bundles. Integration role is extending the builtin matrix to z15 features. Risk/study note: result structs containing both vector and condition code are a recurring SystemZ pattern worth recognizing.
