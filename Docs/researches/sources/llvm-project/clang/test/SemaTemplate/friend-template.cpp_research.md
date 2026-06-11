# Research: sources/llvm-project/clang/test/SemaTemplate/friend-template.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/friend-template.cpp`
Purpose: broad coverage of friend template declarations, friend function definitions, redeclarations, invalid friend specializations, dependent nested friends, and access effects. Key symbols are `test1::X`, `test2::X0/X1`, `FriendTemplateDefinition::X`, `PR8649`, `PR12585`, and `rdar12350696`; integration is friend injection plus template redeclaration logic, with risk in scope, access, and partial-specialization legality.
