# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-deeply.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-deeply.cpp`
Purpose: positive stress test for very deep nested member-template instantiation and one nested member-struct case (`Foo<int>::Bar`). Key symbols are `A::B::C::D::E` and `Foo<T>::Bar`; integration is depth/scoping robustness rather than diagnostics.
