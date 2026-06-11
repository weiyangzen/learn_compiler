# Research: sources/llvm-project/clang/test/Analysis/copypaste/sub-sequences.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/copypaste/sub-sequences.cpp`
Checks that clone matching can align a subsequence of one function with a whole sequence in another. `max` contains extra logging before the duplicated body; the checker should still match the suffix against `maxClone`.
