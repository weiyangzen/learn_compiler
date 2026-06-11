# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector5-error.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector5-error.c`
Purpose: Negative sema test for z17 `veval` immediate range checking. Important symbol is `test_integer`, which verifies both out-of-range and non-constant errors. Integration role is minimal but keeps the newest builtin family honest. Risk/study note: this file exists because `veval` takes a wider `0..255` immediate than some earlier families.
