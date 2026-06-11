# Research: sources/llvm-project/clang/test/Analysis/cstring-syntax.c

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/cstring-syntax.c`
Main bad-size-argument suite for `strncat`, `strlcpy`, and `strlcat` across multiple target triples. It checks the checker’s syntax-level heuristics for obviously unsafe third arguments, including raw `sizeof(src)` misuse and offset destination pointers. Study note: these are mostly API-usage warnings, not symbolic execution bugs.
