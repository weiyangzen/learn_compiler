# Research: sources/llvm-project/clang/test/CodeGen/2008-09-22-bad-switch-type.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2008-09-22-bad-switch-type.c`
Purpose: regression for switch case labels formed from relational expressions cast to `unsigned long long`. Key function `f0` contains six such switches; risk is case constant typing and folding.
