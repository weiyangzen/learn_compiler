# Research: sources/llvm-project/clang/test/Analysis/copypaste/expr-types.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/copypaste/expr-types.cpp`
Negative test proving operand types matter in clone detection. `foo1` and `foo2` have the same surface structure but use `int` vs `long`, so they must not be reported as clones.
