# Research: sources/llvm-project/clang/test/Analysis/func.c

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/func.c`
- Purpose: function-pointer calling semantics test.
- Important symbols: `f`, `g`, `f2`, `f3`, and null-pointer call cases.
- Integration/risk notes: verifies that calling through a function pointer constrains it non-null on the live path and that definite null calls are diagnosed as fatal.
