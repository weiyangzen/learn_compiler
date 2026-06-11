# Research: sources/llvm-project/clang/test/Preprocessor/undef-error.c

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/undef-error.c`
Purpose: confirms `#undef` rejects trailing tokens under pedantic errors. The case `#undef a b` should emit “extra tokens at end of #undef directive”. Integration role is basic directive syntax enforcement. Study note: minimal regression test for directive parsing.
