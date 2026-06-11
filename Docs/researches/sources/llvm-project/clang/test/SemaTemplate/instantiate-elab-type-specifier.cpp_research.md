# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-elab-type-specifier.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-elab-type-specifier.cpp`
Purpose: positive regression for elaborated type specifier selection when a base class has both a nested type and a data member named `foo`. Key symbols are `Base<T>::foo` and `Derived<T>::type`; integration is dependent name classification in elaborated type specifiers.
