# Research: sources/llvm-project/clang/test/Sema/warn-char-subscripts.c

Source group: `group-006058-08d13b801705`
Grouped report: `Docs/researches/groups/group-006058-08d13b801705_research.md`

## `sources/llvm-project/clang/test/Sema/warn-char-subscripts.c`
- Purpose: tests `-Wchar-subscripts` in C, plus interaction with out-of-bounds constant analysis.
- Important symbols: repeated `t1`..`t14` cases using plain `char`, typedef aliases, signed/unsigned char, literal `'a'`, and `const char b = -1`.
- Dependencies/integration: also run with the experimental constant interpreter; combines type-based warning with array-bounds warning when the char value is known negative.
- Risks/study notes: C mode warns even for `const char b = 'a'`, unlike the C++ variant.
