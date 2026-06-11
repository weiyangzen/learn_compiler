# Research: sources/llvm-project/clang/test/Driver/aarch64-features.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-features.c`
Purpose: broad AArch64 driver policy test for defaults like unwind tables, unsigned `char`, FMV enablement, and outline atomics across targets and runtimes. Important variables are target OS, `rtlib`, GCC toolchain version, `-m(no-)fmv`, and `-m(no-)outline-atomics`. Risk/study: one of the densest AArch64 driver behavior specs in this subset.
