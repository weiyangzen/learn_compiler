# Research: sources/llvm-project/clang/test/Analysis/copypaste/function-try-block.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/copypaste/function-try-block.cpp`
Ensures function try blocks are traversed for clone detection. Two identical non-compound function definitions using `try/catch` should still produce a duplicate warning/note pair.
