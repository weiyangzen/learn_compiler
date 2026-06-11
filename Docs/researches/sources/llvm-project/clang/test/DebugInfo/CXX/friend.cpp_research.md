# Research: sources/llvm-project/clang/test/DebugInfo/CXX/friend.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/friend.cpp`
Purpose: regression that friend declarations do not emit `DW_TAG_friend`, avoiding unnecessary debug bloat. Key symbols are `MyFriend`, `SomeClass`, `SomeClass::SomeType`, and `MyFriend::func`. Study note: the absence check is the main point.
