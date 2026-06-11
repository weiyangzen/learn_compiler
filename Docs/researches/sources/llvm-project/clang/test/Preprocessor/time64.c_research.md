# Research: sources/llvm-project/clang/test/Preprocessor/time64.c

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/time64.c`
Purpose: checks automatic `_FILE_OFFSET_BITS` and `_TIME_BITS` predefines for Linux `t64` triples. Plain GNU/EABI triples should not define them; `gnut64`/`gnueabit64`/`gnueabihft64` should define both as `64`. Dependency is solely target triple parsing. Integration role is libc/ABI coordination through target naming.
