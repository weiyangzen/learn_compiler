# Research: sources/llvm-project/clang/test/CodeGen/2007-11-07-CopyAggregateAlign.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-11-07-CopyAggregateAlign.c`
Purpose: verifies aggregate copy uses the correct natural alignment in allocas and `llvm.memcpy`. Important symbol is `struct A`; checks expect align `2`.
