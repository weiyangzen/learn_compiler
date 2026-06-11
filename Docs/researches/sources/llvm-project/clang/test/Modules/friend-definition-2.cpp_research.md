# Research: sources/llvm-project/clang/test/Modules/friend-definition-2.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/friend-definition-2.cpp`
Purpose: regression for inline friend function definitions inside class templates duplicated across modules, ensuring the primary definition stays associated with the correct template. Role: AST merge/ODR handling for friend definitions. Risk: Windows and non-Windows both exercised due to ABI differences.
