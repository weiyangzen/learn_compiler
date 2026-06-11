# Research: sources/llvm-project/clang/test/Analysis/std-c-library-functions-char-uchar-conv.c

Source group: `group-005046-e97b1e3cfdb4`
Grouped report: `Docs/researches/groups/group-005046-e97b1e3cfdb4_research.md`

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-char-uchar-conv.c`
Purpose: regression for false `unix.Errno` reports when `char *` APIs are called through casts from `unsigned char *`. Important symbols are `getcwd`, `fgets`, `mkdtemp`, `fputc`, and simulated `errno`. Integration role is cast/region normalization around modeled library calls.
