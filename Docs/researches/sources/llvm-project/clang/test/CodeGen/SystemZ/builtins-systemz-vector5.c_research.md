# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector5.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector5.c`
Purpose: Positive z17 builtin coverage for new gather/expand and 128-bit vector arithmetic helpers. Important symbols are `test_core` and `test_integer`, with checks for `vgem*`, `vuphg/vuplg`, 128-bit averages, `veval`, high/low multiply-accumulate variants, and 128-bit compare builtins returning `{i128, cc}`. Integration role is extending the vector builtin surface into 128-bit lane and z17-specific operations. Risk/study note: many APIs cross between vector lane types and scalar `i128`, so representation changes are a common regression area.
