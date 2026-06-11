# Research: sources/llvm-project/clang/test/Modules/friend-definition.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/friend-definition.cpp`
Purpose: simpler friend-definition merge test with imported modules `A`, `B`, `C`. Key symbols: `A<T>`, `operator+`, `func_1`. Role: ensures inline friend definitions from class templates remain callable after multiple imports. Risk: compile-only.
