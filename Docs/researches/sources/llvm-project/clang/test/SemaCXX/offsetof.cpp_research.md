# Research: sources/llvm-project/clang/test/SemaCXX/offsetof.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/offsetof.cpp`
Older/C++98-oriented `__builtin_offsetof` test covering non-POD warnings, base-class members, array indexes, bit-fields, anonymous structs, virtual bases, and invalid inline type definitions. It integrates record-layout semantics and constant-expression treatment; risks are mostly layout/diagnostic regressions.
