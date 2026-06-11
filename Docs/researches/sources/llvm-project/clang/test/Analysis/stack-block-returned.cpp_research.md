# Research: sources/llvm-project/clang/test/Analysis/stack-block-returned.cpp

Source group: `group-005046-e97b1e3cfdb4`
Grouped report: `Docs/researches/groups/group-005046-e97b1e3cfdb4_research.md`

## `sources/llvm-project/clang/test/Analysis/stack-block-returned.cpp`
Purpose: targeted Objective-C blocks/C++ reference test for returning a block that lives on the stack. Important symbols are `__block int i`, reference binding `qq`, and returned `bptr`. Integration role is stack-escape diagnosis for block objects, not general control flow.
