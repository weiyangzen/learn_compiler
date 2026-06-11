# Research: sources/llvm-project/clang/test/Misc/warn-in-system-macro-def.c

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Misc/warn-in-system-macro-def.c`
Tests warning attribution through system macro definitions: local `isnan` macro, system-header `ISNAN` alias, and `-Wdouble-promotion`. Role is ensuring expansion notes mention both macros even with system-header suppression rules. Risk/study: Apple triple and diagnostic wording are relevant.
