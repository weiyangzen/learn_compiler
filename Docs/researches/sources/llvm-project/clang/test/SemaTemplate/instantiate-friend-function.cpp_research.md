# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-friend-function.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-friend-function.cpp`
Purpose: positive regression for friend function template declarations inside class templates, including operator templates and deleted friend definitions. Key symbols are `PR10856::operator-`, `PR10856_Root::g`, and `PR43400::X`; integration is friend injection plus emitted symbol naming, with ABI relevance shown by FileCheck.
