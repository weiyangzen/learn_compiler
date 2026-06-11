# Research: sources/llvm-project/clang/test/CodeGen/2003-10-06-NegateExprType.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-10-06-NegateExprType.c`
Purpose: compile-only regression for pointer subtraction expression used as a discarded value. Key code is `B - &A[5];`; study note is about expression typing and IR emission for unused pointer diffs.
