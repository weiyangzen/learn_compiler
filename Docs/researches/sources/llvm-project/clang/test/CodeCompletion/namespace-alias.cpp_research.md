# Research: sources/llvm-project/clang/test/CodeCompletion/namespace-alias.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/namespace-alias.cpp`
Tests completion after `namespace New =` inside `N2`, where only namespace-like entities should be suggested. The presence of class `N3` outside and alias `I4` inside helps verify correct filtering between types and namespaces/aliases.
