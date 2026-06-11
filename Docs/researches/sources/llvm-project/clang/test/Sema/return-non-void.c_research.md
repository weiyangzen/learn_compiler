# Research: sources/llvm-project/clang/test/Sema/return-non-void.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/return-non-void.c`
Minimal warning/error test that `return;` in a non-void function is diagnosed in both C99 and C90 verification modes. This isolates one canonical return-type mismatch.
