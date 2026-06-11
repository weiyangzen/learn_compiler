# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-partial-spec.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-partial-spec.cpp`
Purpose: positive C++14 coverage for nested class-template partial specialization and variable-template partial specialization inside a class template. Key symbols are `A<T>::B<U*>`, `B<T>::var1<U*>`, and `B<T>::var2<U*>`; integration is partial-specialization attachment for members.
