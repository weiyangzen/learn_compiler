# Research: sources/llvm-project/clang/test/Sema/m68k-rtdcall.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/m68k-rtdcall.c`
Purpose: validates the `m68k_rtd` calling convention rules, including prototype requirements, variadic prohibition, redeclaration compatibility, pointer types, and attribute misuse. Important symbols/config: runs with and without `-mrtd`, functions `nonvariadic*`, `variadic`, pointer vars `a`..`d`, and invalid attributed variable/argument cases; integration role is target-specific calling-convention semantic checking; risk/study note: behavior differs depending on whether the target default is already `m68k_rtd`, which the dual verification labels capture.
