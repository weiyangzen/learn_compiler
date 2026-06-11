# Research: sources/llvm-project/clang/test/Sema/Inputs/format-unused-system-args.h

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/Inputs/format-unused-system-args.h`
Purpose: macro fixture for `-Wformat-extra-args`. Important macros are `PRINT2` and `PRINT1`, where extra arguments are introduced by a header macro rather than user code. Role: lets tests verify that format-extra-args diagnostics do not blame system-header-supplied arguments.
