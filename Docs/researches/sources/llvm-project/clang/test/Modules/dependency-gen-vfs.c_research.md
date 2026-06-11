# Research: sources/llvm-project/clang/test/Modules/dependency-gen-vfs.c

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/dependency-gen-vfs.c`
Purpose: checks dependency-file generation with a VFS overlay maps the real underlying header, not only the virtual path. Role: module + VFS + depfile regression. Risk: exact depfile contents/order matter.
