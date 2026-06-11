# Research: sources/llvm-project/clang/test/SemaCXX/prefetch-enum.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/prefetch-enum.cpp`
Regression ensuring enum constants are accepted as the locality argument to `__builtin_prefetch`. `A = 3` is the key probe. Integration is builtin argument type checking.
