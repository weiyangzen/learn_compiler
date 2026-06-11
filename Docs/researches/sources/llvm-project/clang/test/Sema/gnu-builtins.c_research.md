# Research: sources/llvm-project/clang/test/Sema/gnu-builtins.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/gnu-builtins.c`
Purpose: checks that GNU-mode library builtins like `index` reserve names differently from standard C modes. Important symbols/config: paired GNU and standard runs, no diagnostics in standard modes, and a single conflicting global `int index;`; integration role is builtin-name injection policy coverage; risk/study note: comments note the diagnostics are not ideal, so this also locks in current behavior.
