# Research: sources/llvm-project/clang/test/CodeCompletion/comments.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/comments.cpp`
Smoke test proving completion requests inside line/block comments and inside an included header comment do not crash. The file mostly wires `comments.h` and local comment markers into three completion locations.
