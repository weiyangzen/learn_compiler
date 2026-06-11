# Research: sources/llvm-project/clang/test/Driver/mdefault-visibility-export-mapping.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/mdefault-visibility-export-mapping.c`
Purpose: checks that `-mdefault-visibility-export-mapping=explicit` is accepted on AIX and rejected on Linux. Integration role: preserves a platform-specific visibility/export control surface. Risk: the option name is long and diagnostic matching is exact.
