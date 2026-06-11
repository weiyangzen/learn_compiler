# Research: sources/llvm-project/clang/test/VFS/include-mixed-real-and-virtual.c

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/VFS/include-mixed-real-and-virtual.c`
Purpose: ensures a translation unit can include both a virtual overlay header (`not_real.h`) and a real filesystem header (`real.h`) in one compile. `foo()` calls both `bar()` and `baz()`. Integration role is mixed-source header lookup correctness.
