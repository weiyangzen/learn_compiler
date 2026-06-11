# Research: sources/llvm-project/clang/test/Sema/Inputs/warn-unused-but-set-static-global-header.h

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/Inputs/warn-unused-but-set-static-global-header.h`
Purpose: header fixture with a static global `header_set_unused` and helper `header_init`. Role: ensures header-defined static globals that are only set do not trigger the same warnings as user TU globals.
