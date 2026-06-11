# Research: sources/llvm-project/clang/test/DebugInfo/CXX/method2.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/method2.cpp`
Verifies `-flimit-debug-info` still preserves `const` qualification on member function types (`A::bar(int) const`). The important configuration is limited debug info, and the regression risk is qualifier stripping during type deduplication/pruning.
