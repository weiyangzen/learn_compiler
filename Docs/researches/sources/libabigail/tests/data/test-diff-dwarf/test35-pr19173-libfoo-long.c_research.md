# Research: sources/libabigail/tests/data/test-diff-dwarf/test35-pr19173-libfoo-long.c

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test35-pr19173-libfoo-long.c`
Bug-regression source compiled four ways via GCC/Clang and with/without `-DLONG`. The only ABI surface is global array `buggy_symbol` sized `5` or `10` under `#ifdef LONG`. Integration role: compare compiler/debug disagreement around array size changes from bug 19173.
