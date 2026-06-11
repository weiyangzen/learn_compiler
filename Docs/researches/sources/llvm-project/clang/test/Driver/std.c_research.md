# Research: sources/llvm-project/clang/test/Driver/std.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/std.c`
Purpose: baseline trigraph behavior test for C modes and explicit `-trigraphs`/`-ftrigraphs`/`-fno-trigraphs` ordering. The visible study point is that `-ansi` enables trigraphs unless explicitly disabled, while GNU modes do not unless explicitly enabled. Risk: simple but important for standards-mode precedence.
