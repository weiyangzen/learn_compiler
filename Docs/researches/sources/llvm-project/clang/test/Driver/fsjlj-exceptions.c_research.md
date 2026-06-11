# Research: sources/llvm-project/clang/test/Driver/fsjlj-exceptions.c

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/fsjlj-exceptions.c`
Purpose: validates when `-fexceptions` implies or does not imply `-exception-model=sjlj`. Important cases are iOS ARM defaulting to SJLJ and MinGW using SJLJ only when explicitly requested via `-fsjlj-exceptions`. Dependencies: driver `-###` output only. Study note: useful entry point for exception-model target defaults in the driver/toolchain layer.
