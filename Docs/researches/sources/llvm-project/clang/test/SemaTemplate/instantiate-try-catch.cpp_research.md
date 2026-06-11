# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-try-catch.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-try-catch.cpp`
Purpose: tests catch-parameter legality in instantiated templates, especially rvalue-reference catches and inaccessible copy constructors for caught objects. Key symbols are `TryCatch0<T>::f` and `PR10232::Templated<T>::Exception`; integration is exception object semantics during catch-clause instantiation.
