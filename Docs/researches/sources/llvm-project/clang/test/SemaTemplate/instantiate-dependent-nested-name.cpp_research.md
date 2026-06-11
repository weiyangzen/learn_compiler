# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-dependent-nested-name.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-dependent-nested-name.cpp`
Purpose: positive test for dependent nested-name use through a dependent base (`Y<T>::A`) resolving to a typedef. Key symbols are `X<T>::A`, `Y<T>`, and `Z<T>`; integration is dependent nested-name instantiation.
