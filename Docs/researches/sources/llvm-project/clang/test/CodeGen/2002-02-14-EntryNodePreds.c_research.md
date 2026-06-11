# Research: sources/llvm-project/clang/test/CodeGen/2002-02-14-EntryNodePreds.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-02-14-EntryNodePreds.c`
Purpose: regression for illegal CFG edges to entry blocks. Important code is `do_merge` with infinite `while (1)` and early return through `basel->next`; integration is compile-only; risk is malformed LLVM predecessor structure.
