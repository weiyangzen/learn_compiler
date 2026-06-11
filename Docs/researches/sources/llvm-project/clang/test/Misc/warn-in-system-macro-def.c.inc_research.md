# Research: sources/llvm-project/clang/test/Misc/warn-in-system-macro-def.c.inc

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Misc/warn-in-system-macro-def.c.inc`
Declares `__isnan*` overloads and macro `#define ISNAN isnan`; fixture only. Integration role is supplying a “system” macro layer. Risk/study: keep definitions minimal so warning comes from expansion path, not declarations.
