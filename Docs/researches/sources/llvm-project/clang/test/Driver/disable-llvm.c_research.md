# Research: sources/llvm-project/clang/test/Driver/disable-llvm.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/disable-llvm.c`
Purpose: tests special driver handling of `-disable-llvm-passes` and legacy spellings, while leaving plain `-mllvm -disable-llvm-passes` untouched. Role: cc1-vs-mllvm option routing contract. Risk: historical aliases and direct cc1 options can be confused.
