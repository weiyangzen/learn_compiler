# Research: sources/llvm-project/clang/test/PCH/cxx2a-for-init-statement.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx2a-for-init-statement.cpp`
Purpose: AST-print round-trip test for C++20 range-for with an init-statement. Important symbol is `for (int arr[3]; int n : arr) {}`. Dependencies/integration: new range-for syntax node shape in PCH printer. Risk/study note: purely syntactic/pretty-print coverage.
