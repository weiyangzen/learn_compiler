# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-friend-class.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-friend-class.cpp`
Purpose: positive smoke test that an undeclared friend class template name can be introduced by friendship inside a class template. Key symbols are `X<T>` and `friend class Y;`; integration is friend injection.
