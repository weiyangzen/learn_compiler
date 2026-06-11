# Research: sources/llvm-project/clang/test/SemaCXX/crash-lambda-12645424.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/crash-lambda-12645424.cpp`
Purpose: crash regression for a template-heavy expression `on(0) >> [] {}` that should simply fail overload resolution. Important symbols are the nested metaprogramming helpers and `rvalue_builder::operator>>`. Integration role is generic-lambda overload resolution stability.
