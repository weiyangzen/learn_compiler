# Research: sources/llvm-project/clang/test/Analysis/cstring-syntax-weird.c

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/cstring-syntax-weird.c`
No-crash test for weird `strlcpy` declarations whose size parameter is `int`, plus enum constants as length arguments. Purpose is robustness of `unix.cstring.BadSizeArg` when signatures deviate from the expected libc prototype.
