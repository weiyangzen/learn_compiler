# Research: sources/llvm-project/clang/test/CodeGenCXX/arm.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/arm.cpp`
- Purpose: Broad APCS-GNU ARM regression suite covering constructors/destructors returning `this`, global dtors via `atexit`, array new/delete cookies, local static guards with EH cleanup, virtual delete, and over-aligned array cookies.
- Key points: `test1` checks C1/D1 return the `this` pointer; `test3`/`test4` cover array allocation/deallocation and sized delete; `test7`/`test8` cover guarded local statics with `__cxa_guard_*`; `test9` checks 16-byte cookie layout for over-aligned arrays. Risks/study notes: this file is essentially an ABI survey for old ARM C++ lowering and mixes several independent edge cases.
