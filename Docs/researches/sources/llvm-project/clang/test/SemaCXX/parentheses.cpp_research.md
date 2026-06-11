# Research: sources/llvm-project/clang/test/SemaCXX/parentheses.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/parentheses.cpp`
Single warning test for `-Wlogical-op-parentheses`: `false && false || array[...]` should warn and suggest parentheses in a template context. Integration is precedence-warning emission on dependent expressions.
