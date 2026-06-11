# Research: sources/llvm-project/clang/test/Sema/warn-vla.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-vla.c`
Small standards warning test for `-Wvla` across a local VLA, a VLA parameter, and a VLA in a prototype. Runs in both C99 and C89 confirm the warning is tied to VLA usage, not just non-C99 mode. No fix-it behavior is involved.
