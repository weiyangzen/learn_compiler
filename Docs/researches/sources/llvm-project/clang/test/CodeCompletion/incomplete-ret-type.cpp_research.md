# Research: sources/llvm-project/clang/test/CodeCompletion/incomplete-ret-type.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/incomplete-ret-type.cpp`
Recovery test where return/parameter types are incomplete or unresolved, but completion in parameter position should still offer normal visible names/types. `int`, `int_typedef`, and `int_value` are the expected baseline suggestions.
