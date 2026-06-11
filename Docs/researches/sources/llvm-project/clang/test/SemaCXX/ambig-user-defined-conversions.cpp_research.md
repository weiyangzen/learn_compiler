# Research: sources/llvm-project/clang/test/SemaCXX/ambig-user-defined-conversions.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ambig-user-defined-conversions.cpp`
Purpose: verifies ambiguous overload resolution when multiple user-defined conversion paths exist. Key namespaces cover base-subobject conversion ambiguity, constructor-vs-conversion-function ambiguity, logical-not on diamond inheritance, and assignment ambiguity. Integration role is overload ranking and diagnostic candidate emission; risks are “best viable” heuristics accidentally choosing a path.
