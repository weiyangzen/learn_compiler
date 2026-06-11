# Research: sources/llvm-project/clang/test/Sema/builtins-gnu-mode.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-gnu-mode.c`
Purpose: confirm that common GNU/POSIX library identifiers can still be used as plain variables in C99 without builtin-name conflicts. It has no executable logic and expects no diagnostics. Integration role: protects frontend name lookup / builtin fallback behavior in GNU mode. Study note: this is a namespace collision regression test.
