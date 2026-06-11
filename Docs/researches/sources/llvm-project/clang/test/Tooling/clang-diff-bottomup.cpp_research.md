# Research: sources/llvm-project/clang/test/Tooling/clang-diff-bottomup.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Tooling/clang-diff-bottomup.cpp`
Purpose: tests bottom-up AST matching with optimal matching disabled (`-s=0`). The `DEST` branch comments compute Jaccard similarity to explain why `f1` matches as a unit but `f2` does not. Integration role is algorithmic regression for heuristic subtree matching.
