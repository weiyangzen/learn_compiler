# Research: sources/llvm-project/clang/test/OpenMP/split_nested_outer_only.c

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_nested_outer_only.c`
Confirms `split` attaches only to the outer canonical loop of a nested loop nest. The sole assertion is `CHECK-COUNT-1: .split.iv`, ensuring the inner `for` remains untransformed. Dependencies are associated-statement binding and transform scoping. Risk is recursive transformation of nested loops when only the directly associated loop should change.
