# Research: sources/llvm-project/clang/test/CodeGen/2009-06-14-anonymous-union-init.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2009-06-14-anonymous-union-init.c`
Purpose: checks initialization/layout of structs containing anonymous unions, including truly empty ones and target-specific empty-struct representation. Important symbols are `sysfs_root` and `foo`; integration is constant layout on Linux vs MSVC.
