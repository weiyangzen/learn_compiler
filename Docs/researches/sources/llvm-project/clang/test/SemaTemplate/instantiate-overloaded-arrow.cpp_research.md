# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-overloaded-arrow.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-overloaded-arrow.cpp`
Purpose: positive regression for repeated use of overloaded `operator->` inside a template. Key symbols are `Iter::operator->` and `Foo<T>`; integration is member-access expression rewriting.
