# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/aix-ptr-glue.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/aix-ptr-glue.c`
Purpose: verifies the AIX PowerPC target feature `+use-ptrgl-helper` appears in emitted function attributes only when requested; the only runtime symbol is `test()`, while RUN lines compare enabled versus default builds; integration role is target-feature plumbing from command line to per-function IR attributes; risk/study note: there is no functional codegen assertion beyond attribute presence/absence.
