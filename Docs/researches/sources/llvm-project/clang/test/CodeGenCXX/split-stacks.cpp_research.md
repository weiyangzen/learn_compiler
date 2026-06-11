# Research: sources/llvm-project/clang/test/CodeGenCXX/split-stacks.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/split-stacks.cpp`
Tests propagation of the `"split-stack"` function attribute under `-fsplit-stack`, and suppression via `[[gnu::no_split_stack]]` on ordinary and templated functions. Its integration role is purely attribute emission and inheritance across instantiations.
