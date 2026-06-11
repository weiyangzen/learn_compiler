# Research: sources/llvm-project/clang/test/CodeGen/2002-07-30-VarArgsCallFailure.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-07-30-VarArgsCallFailure.c`
Purpose: smoke test for varargs call emission with post-increment side effect. Key code is `test(Buf, "n%%%d", tcount++);`; integration is compile-only; risk is argument order/format-string constant lowering.
