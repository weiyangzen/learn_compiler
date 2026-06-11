# Research: sources/llvm-project/clang/test/Analysis/std-c-library-posix-crash.c

Source group: `group-005046-e97b1e3cfdb4`
Grouped report: `Docs/researches/groups/group-005046-e97b1e3cfdb4_research.md`

## `sources/llvm-project/clang/test/Analysis/std-c-library-posix-crash.c`
Purpose: crash-only POSIX regression for `mmap`/`mmap64` with large integer types and modeled summaries enabled. Important symbols are `off_t`, `off64_t`, `size_t`, and `test(long len)`. Integration role is robustness of summary application to atypical but valid prototypes.
