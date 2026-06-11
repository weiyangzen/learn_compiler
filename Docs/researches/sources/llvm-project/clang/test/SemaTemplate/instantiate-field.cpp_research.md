# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-field.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-field.cpp`
Purpose: checks field instantiation rules for illegal function-type fields, non-integral bit-fields, mutable invalid types, destructor-triggered concept-check style machinery, and undefined nested members. Key symbols are `X<T>`, `PR7123::*`, `PR7355::A<T>::D`, and `PR8712::B`; integration is class layout/member-type validation, with risk in diagnostic timing for nested class instantiation.
