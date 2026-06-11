# Research: sources/llvm-project/clang/test/VFS/vfsroot-with-overlay.c

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/VFS/vfsroot-with-overlay.c`
Purpose: combines a VFS root with a second overlay loaded from inside that VFS root. Including `not_real.h` and calling `bar()` proves nested overlay discovery works. Integration role is stacked virtual filesystems where the overlay file itself is virtual.
