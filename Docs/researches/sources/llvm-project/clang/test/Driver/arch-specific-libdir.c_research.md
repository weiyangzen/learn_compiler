# Research: sources/llvm-project/clang/test/Driver/arch-specific-libdir.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/arch-specific-libdir.c`
Purpose: tests that the driver adds `{resource-dir}/lib/linux/<arch>` to link search paths only when that subdirectory exists, across i386/i686/x86_64/arm/aarch64. Integration role: lower-level companion to the rpath test, focusing only on `-L` behavior. Risk is path regex brittleness.
