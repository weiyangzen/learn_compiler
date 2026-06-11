# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-complete.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-complete.cpp`
Purpose: tests contexts that require a complete class-template instantiation: fields, subscripting pointers, pointer arithmetic, `new`, member pointers, base binding, conversions, and dependent inheritance. Key symbols are `X<T>`, `X1/X2/X3`, `PR6376::Y`, `TemporaryObjectCopy::X`, `PR7080::X`, `pr7199::B`, and `PR8425`; integration is completeness triggering logic, with risk in over- or under-instantiating.
