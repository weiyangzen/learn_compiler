# Research: sources/llvm-project/clang/test/CodeGen/2007-05-07-PaddingElements.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-05-07-PaddingElements.c`
Purpose: checks target-specific struct return layout includes tail padding on AIX but not Linux. Key symbol is `struct s { double d1; int s1; };` and function `foo`; integration is ABI/layout differences.
