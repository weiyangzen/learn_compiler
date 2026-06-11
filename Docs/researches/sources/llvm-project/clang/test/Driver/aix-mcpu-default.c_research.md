# Research: sources/llvm-project/clang/test/Driver/aix-mcpu-default.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aix-mcpu-default.c`
Purpose: verifies the default AIX target CPU is `pwr7` across AIX 7.1, 7.2, and unspecified levels, with user override via `-mcpu=pwr6`. Integration role: documents driver default CPU policy rather than backend CPU selection. Risk: any platform-default retuning will break many checks at once.
