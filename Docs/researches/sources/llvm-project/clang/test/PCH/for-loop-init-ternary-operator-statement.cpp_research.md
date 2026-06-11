# Research: sources/llvm-project/clang/test/PCH/for-loop-init-ternary-operator-statement.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/for-loop-init-ternary-operator-statement.cpp`
Purpose: AST-print regression for C++ for-loop condition declarations containing ternary operators. Important symbol is `for (int i = 0; int x = i < 2 ? 1 : 0; i++)`. Dependencies/integration: statement printing after PCH import. Risk/study note: syntax-preservation test.
