# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/do.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/do.c`
Purpose: checks key-instruction grouping for `do { } while (--A);`, splitting decrement, compare, and branch into separate atoms. Important symbol is `a(int A)`. Integration is loop-control annotation policy; study note: comments flag open design questions, so this file documents current behavior more than an obviously final one.
