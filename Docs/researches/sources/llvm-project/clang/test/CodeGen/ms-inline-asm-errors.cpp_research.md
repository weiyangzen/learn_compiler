# Research: sources/llvm-project/clang/test/CodeGen/ms-inline-asm-errors.cpp

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-inline-asm-errors.cpp`
Purpose: negative diagnostic test. `t_fail` references overloaded method `A.foo` as a field inside asm and must produce `Unable to lookup field reference!`. Integration role is error reporting in asm semantic analysis; risk is accepting ambiguous/member-function references silently.
