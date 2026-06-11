# Research: sources/llvm-project/clang/test/DebugInfo/CXX/line-if-2.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/line-if-2.cpp`
Verifies that `if` conditions with init-statements or simple comparisons attach both the compare and conditional branch to the same lexical-block scope when column info is disabled. It depends on `-debug-info-kind=limited -gno-column-info` and `#line` remapping, and its value is catching scope-splitting bugs in `DILocation`/`DILexicalBlock` generation for modern C++ `if` syntax.
