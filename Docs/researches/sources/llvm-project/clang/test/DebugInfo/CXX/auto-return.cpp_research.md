# Research: sources/llvm-project/clang/test/DebugInfo/CXX/auto-return.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/auto-return.cpp`
Purpose: checks that a member function with C++11 `auto` return type is represented with its deduced concrete return type in debug info, not literal `"auto"`. Key symbols are `myClass::findMax`, its declaration/definition linkage, and the `double` `DIBasicType`. Study note: declaration-definition pairing is part of the regression.
