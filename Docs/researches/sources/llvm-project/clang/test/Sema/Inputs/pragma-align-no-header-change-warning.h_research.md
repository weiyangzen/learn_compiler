# Research: sources/llvm-project/clang/test/Sema/Inputs/pragma-align-no-header-change-warning.h

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/Inputs/pragma-align-no-header-change-warning.h`
Purpose: alignment-state fixture that sets `#pragma options align=mac68k`, declares `struct S`, then resets. Role: used to ensure include-time pragma state changes do not spuriously warn when the header restores the prior state.
