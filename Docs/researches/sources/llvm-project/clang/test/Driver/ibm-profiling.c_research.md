# Research: sources/llvm-project/clang/test/Driver/ibm-profiling.c

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/ibm-profiling.c`
Purpose: tests profiling option behavior on z/OS and AIX. Important coverage: `-pg` is rejected on z/OS, `-p` remains meaningful for non-linking on AIX, and on AIX the last of `-p`/`-pg` determines startup object (`mcrt0.o` vs `gcrt0.o`) and profiled library search paths. Integration role: target-specific profiling runtime selection. Study note: this is a compact example of argument-precedence affecting linker startup/runtime objects.
