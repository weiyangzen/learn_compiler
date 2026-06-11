# Research: sources/llvm-project/clang/test/Modules/cxx-linkage-cache.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/cxx-linkage-cache.cpp`
Purpose: tests caching of C++ linkage names and visibility after module import. Key symbols: unknown `T`, `D::U<int>`, `f(u)`. Role: regression for stale/hidden linkage info. Risk: declarations live in imported input.
