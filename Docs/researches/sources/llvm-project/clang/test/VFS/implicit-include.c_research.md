# Research: sources/llvm-project/clang/test/VFS/implicit-include.c

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/VFS/implicit-include.c`
Purpose: verifies `-include not_real.h` works when the included header is provided only through a VFS overlay. `foo()` then calls `bar()` from the remapped header. Integration role is implicit include path resolution under overlays.
