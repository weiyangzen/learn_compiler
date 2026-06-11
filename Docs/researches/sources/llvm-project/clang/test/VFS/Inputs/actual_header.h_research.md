# Research: sources/llvm-project/clang/test/VFS/Inputs/actual_header.h

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/VFS/Inputs/actual_header.h`
Purpose: real header content used behind multiple VFS overlays. It defines `void bar(void);`, which downstream virtual includes call. Integration role is canonical underlying content for remapped virtual headers.
