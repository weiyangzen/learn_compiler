# Research: sources/llvm-project/clang/test/Sema/gnu89.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/gnu89.c`
Purpose: tiny GNU89-specific behavior check that `restrict` in a prototype parses and `main` returning `void` is warned on under pedantic mode. Important symbols/config: `-std=gnu89 -pedantic`; integration role is legacy dialect compatibility coverage; risk/study note: only the `main` diagnostic is expected.
