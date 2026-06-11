# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-attr.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-attr.cpp`
Purpose: positive/ABI-relevant coverage for aligned and packed attributes instantiated through templates, including nested typedef attributes and zero-length arrays in packed structs. Key symbols are `A<T>`, `A<T>::B::i16`, `test1::A`, and `test2::fastscriptmember`; integration is record layout under attributes.
