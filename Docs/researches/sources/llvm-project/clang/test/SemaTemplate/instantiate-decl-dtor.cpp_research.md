# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-decl-dtor.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-decl-dtor.cpp`
Purpose: ensures template destructor bodies are instantiated when an object is actually created and destroyed. Key symbols are `A<T>::~A` and `a()` creating `A<int>`; integration is delayed destructor instantiation, with risk in missed diagnostics in destructors.
