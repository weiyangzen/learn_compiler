# Research: sources/llvm-project/clang/test/VFS/directory.c

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/VFS/directory.c`
Purpose: exercises directory remapping and multi-overlay fallback with nested includes. The generated test directories `Underlying`, `Middle`, and `Overlay` plus includes of `B.h`/`C.h` let FileCheck prove which layer supplied each header. Risks/study: good reference for fallthrough order across stacked overlays.
