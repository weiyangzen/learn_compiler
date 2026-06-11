# Research: sources/llvm-project/clang/test/SemaCXX/indirect-goto.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/indirect-goto.cpp`
Purpose: no-crash test for GNU indirect goto with a temporary object expression in the computed label. Symbols/config: `goto *(A(), &&L);`. Dependencies/integration: parser/control-flow support for GNU extension in C++. Risks/study: object lifetime is incidental; the important property is recovery and acceptance.
