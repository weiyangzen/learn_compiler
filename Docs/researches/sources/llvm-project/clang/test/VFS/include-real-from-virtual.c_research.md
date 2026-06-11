# Research: sources/llvm-project/clang/test/VFS/include-real-from-virtual.c

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/VFS/include-real-from-virtual.c`
Purpose: checks that a virtual header (`include_real.h`) can itself include a real filesystem header. `foo()` calls `baz()` declared in the real header. Study note: this is the virtual-to-real include direction.
