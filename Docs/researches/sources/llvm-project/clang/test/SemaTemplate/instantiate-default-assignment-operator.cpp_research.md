# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-default-assignment-operator.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-default-assignment-operator.cpp`
Purpose: ensures implicit/defaulted assignment operators instantiate user-provided member assignment operators in aggregates and derived classes. Key symbols are `RefPtr<T>::operator=`, `PassRefPtr`, `A`, and `B`; integration is special-member synthesis triggering member operator lookup.
