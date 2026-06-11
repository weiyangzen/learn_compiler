# Research: sources/llvm-project/clang/test/Analysis/ctu/onego-existingdef.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/onego-existingdef.cpp`
Regression for one-go CTU when an imported function definition already exists identically in the main TU. `baruser()` calls local `bar()` after importing `other()`, and the analyzer must not bifurcate or conservatively evaluate `bar`; all modes should still prove division by zero.
