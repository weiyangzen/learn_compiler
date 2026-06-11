# Research: sources/llvm-project/clang/test/SemaCXX/types_compatible_p.cpp

Source group: `group-006079-b9aa16f958c5`
Grouped report: `Docs/researches/groups/group-006079-b9aa16f958c5_research.md`

## `sources/llvm-project/clang/test/SemaCXX/types_compatible_p.cpp`
Cross-language test asserting GNU C builtin `__builtin_types_compatible_p` is not available as a C++ expression form. It is run once as C++ and once as C; in C++ mode the line `__builtin_types_compatible_p(int, const int)` is expected to misparse as if it were a function-style cast/expression, producing syntax errors rather than acting as a builtin trait. Integration role is language-mode gating for a C-only extension. Study note: the same source intentionally means different things under `-x c++` and `-x c`.
