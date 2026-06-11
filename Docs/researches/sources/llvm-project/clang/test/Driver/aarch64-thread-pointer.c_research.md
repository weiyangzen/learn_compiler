# Research: sources/llvm-project/clang/test/Driver/aarch64-thread-pointer.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-thread-pointer.c`
Purpose: maps `-mtp=` values (`el0`, `tpidrro_el0`, `el1`, `el2`, `el3`) to corresponding AArch64 target features. Important output features are `+tpidrro-el0` and `+tpidr-el{1,2,3}`. Risk/study: driver-level ABI/runtime model configuration.
