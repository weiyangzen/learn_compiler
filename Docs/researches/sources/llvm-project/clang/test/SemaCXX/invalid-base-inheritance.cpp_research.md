# Research: sources/llvm-project/clang/test/SemaCXX/invalid-base-inheritance.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/invalid-base-inheritance.cpp`
Purpose: no-crash validation for incomplete, non-class, and pointer base-specifiers. Symbols/config: namespace `GH147186`, forward-declared `X`, classes `A`, `Y`, `Z`. Dependencies/integration: parser/Sema recovery for invalid inheritance syntax in C++20 mode. Risks/study: the mixed case `class Z : X*, virtual int` ensures multiple base errors can coexist cleanly.
