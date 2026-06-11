# Research: sources/llvm-project/clang/test/SemaCXX/pascal-strings.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/pascal-strings.cpp`
Checks `-fpascal-strings` behavior with ordinary and wide literals, especially array size accounting for `"\p..."` forms. Overlong initializers `c` and `e` must error. Integration is lexer/string-literal interpretation.
