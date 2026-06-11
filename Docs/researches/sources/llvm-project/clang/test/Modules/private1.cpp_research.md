# Research: sources/llvm-project/clang/test/Modules/private1.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/private1.cpp`
Purpose: same private-header rule as `private.cpp`, but across multiple include roots (`private0/1/2`) and imported `libPrivateN2`. Integration role is ensuring private-header access control still works when the search path spans multiple trees.
