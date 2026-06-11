# Research: sources/llvm-project/clang/test/Sema/heinous-extensions-on.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/heinous-extensions-on.c`
Purpose: same invalid GNU asm cast cases as above, but downgraded to warnings with `-Wno-error=invalid-gnu-asm-cast`. Important symbols/config: identical asm examples, different flag; integration role is diagnostic severity policy coverage; risk/study note: semantic rejection becomes recoverable for compatibility.
