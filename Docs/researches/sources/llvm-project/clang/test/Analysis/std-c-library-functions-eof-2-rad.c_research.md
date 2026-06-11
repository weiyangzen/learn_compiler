# Research: sources/llvm-project/clang/test/Analysis/std-c-library-functions-eof-2-rad.c

Source group: `group-005046-e97b1e3cfdb4`
Grouped report: `Docs/researches/groups/group-005046-e97b1e3cfdb4_research.md`

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-eof-2-rad.c`
Purpose: checks EOF reasoning remains correct with a nonstandard negative binary-literal definition under C23. Important symbols are `#define EOF (-0b11)`, `getc`, and `clang_analyzer_eval(y == EOF)`. Integration role is sign/radix correctness in modeled return ranges.
