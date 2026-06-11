# Research: sources/llvm-project/clang/test/Modules/DebugInfo-fmodule-name.c

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/DebugInfo-fmodule-name.c`
Debug-info test ensuring `-fmodule-name=MainA` with object-format modules emits imported `DIModule` metadata without creating skeleton compile units/dwo IDs. Depends on framework header `MainA/MainPriv.h`. Risk/study: DWARF metadata shape, not C semantics.
