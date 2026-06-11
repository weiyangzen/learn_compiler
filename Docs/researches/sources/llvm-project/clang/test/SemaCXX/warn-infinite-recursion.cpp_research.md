# Research: sources/llvm-project/clang/test/SemaCXX/warn-infinite-recursion.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-infinite-recursion.cpp`
Purpose: exercises `-Winfinite-recursion` across direct recursion, recursion after conditionals/loops, templates, member functions, qualified calls, and evaluated-vs-unevaluated contexts. Dependencies include CFG reachability and instantiation notes (`T`, `Wrapper`, `typeid` cases); risks are false positives/negatives around loops and compile-time-discarded branches, which this file explicitly documents.
