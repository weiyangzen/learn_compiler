# Research: sources/llvm-project/clang/test/Driver/aarch64-toolchain-extra.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-toolchain-extra.c`
Purpose: POSIX-only toolchain discovery regression test using symlinked fake directory trees to ensure Clang finds linker, includes, crt objects, and runtime libraries relative to its own path when no GCC install is detected. Important artifacts are `aarch64-none-elf-ld`, `crt0.o`, `crtbegin.o`, library search paths, and grouped `-lgcc/-lc/-lgloss` linkage. Risk/study: high-value test for fallback bare-metal toolchain discovery behavior.
