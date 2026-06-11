# Research: sources/llvm-project/clang/test/Analysis/copypaste/fold.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/copypaste/fold.cpp`
Checks clone-signature handling of C++17 fold expressions. Differences in fold operator or pack side (`args + ...` vs `... + args`) must prevent clone matching.
