# Research: sources/llvm-project/clang/test/Analysis/consteval-if.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/consteval-if.cpp`
Checks that `if consteval` and `if !consteval` branches are analyzable under C++23 and C++26. Both branches intentionally contain null dereferences; the file’s role is to ensure these newer statement forms do not suppress or skip core diagnostics.
