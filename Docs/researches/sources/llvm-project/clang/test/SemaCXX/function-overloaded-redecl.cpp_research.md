# Research: sources/llvm-project/clang/test/SemaCXX/function-overloaded-redecl.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/function-overloaded-redecl.cpp`
Purpose: checks that top-level cv-qualification on by-value parameter types does not create a distinct overload. Symbols/config: `typedef const int cInt;`, declarations and duplicate definitions of `f`. Dependencies/integration: simple redeclaration/redefinition rule test. Risks/study: useful as a canonical “parameter top-level const is ignored” case.
