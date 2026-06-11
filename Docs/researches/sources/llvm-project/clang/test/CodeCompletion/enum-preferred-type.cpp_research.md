# Research: sources/llvm-project/clang/test/CodeCompletion/enum-preferred-type.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/enum-preferred-type.cpp`
Preferred-type test for enum expressions. In comparisons and assignments involving `N::Color`, completion should prioritize/annotate `Red`, `Blue`, `Orange`, and variable `color` as `N::Color`, documenting enum-aware expected type propagation.
