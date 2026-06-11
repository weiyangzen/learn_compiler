# Research: sources/llvm-project/clang/test/Sema/Inputs/pointer-subtraction.h

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/Inputs/pointer-subtraction.h`
Purpose: header macro fixture for pointer-subtraction diagnostics. The sole symbol `SYSTEM_MACRO(x)` forms `(char *)0 - (x)`, intentionally modeling questionable code from a system macro. Role: tests warning location/suppression when UB-like pointer math originates in a header.
