# Research: sources/llvm-project/clang/test/Driver/dragonfly.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/dragonfly.c`
Purpose: covers DragonFly BSD link command construction, sysroot-based CRT/library search, relocatable `-r` suppression of default link pieces, and forwarding of `-s/-t`. Role: non-Darwin platform linker contract. Risk: path layouts and GCC libdir assumptions are platform-specific.
