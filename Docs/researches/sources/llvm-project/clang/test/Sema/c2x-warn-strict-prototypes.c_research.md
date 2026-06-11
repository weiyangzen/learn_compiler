# Research: sources/llvm-project/clang/test/Sema/c2x-warn-strict-prototypes.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/c2x-warn-strict-prototypes.c`
Purpose: confirm `-Wstrict-prototypes` stays quiet in C2x for `foo();`/`bar()` forms that now mean zero-parameter prototypes. The same source is also run with `-fno-knr-functions`. Integration role: warning policy adjustment for the C23/C2x function-declaration model.
