# Research: sources/llvm-project/clang/test/Parser/backtrack-off-by-one.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/backtrack-off-by-one.cpp`
Purpose: regression for an off-by-one assertion during tentative parsing around a class definition and annotated template-id `A<int>`. The malformed class `B : T A<int> {}` sequence should diagnose differently by language mode but must not crash. Integration role is token annotation + backtracking correctness.
