# Research: sources/llvm-project/clang/test/Preprocessor/mi_opt2.h

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/mi_opt2.h`
Purpose: support header for `mi_opt2.c` with a conventional `#ifndef ITERATING` / `#else` split. Important symbol is token `X` emitted under either branch. Integration role: because `ITERATING` is predefined, only the `#else` branch should matter, and it must not be MI-optimized away across includes. Study note: tiny header, but central to that optimization regression.
