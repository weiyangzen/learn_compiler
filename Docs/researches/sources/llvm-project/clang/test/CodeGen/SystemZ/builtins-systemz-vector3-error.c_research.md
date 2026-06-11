# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector3-error.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector3-error.c`
Purpose: Negative test for z15 vector3 immediate ranges on `vsld` and `vsrd`. Important symbol is `test_integer`, and the immediate domain is visibly `0..7`. Integration role is narrow semantic validation for new z15 builtins. Risk/study note: small file, but it documents the byte-shift range contract cleanly.
