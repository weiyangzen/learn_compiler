# Research: sources/llvm-project/clang/test/CodeGen/arm-vaarg-align.c

Source group: `group-005749-4af066952a2d`
Grouped report: `Docs/researches/groups/group-005749-4af066952a2d_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-vaarg-align.c`
Purpose: ABI-specific varargs alignment test contrasting `aapcs` and `apcs-gnu`. `t1` and `t2` check that `long long` and `double` are rounded up to 8-byte alignment under AAPCS using `getelementptr + 7` and `llvm.ptrmask`, but not under APCS-GNU.

Dependencies/integration: pure Clang CodeGen test gated by `arm-registered-target`. Study note: this is a compact specification of the stack cursor alignment rule inside `va_arg` lowering, and the `NOT` checks are as important as the positive ones.
