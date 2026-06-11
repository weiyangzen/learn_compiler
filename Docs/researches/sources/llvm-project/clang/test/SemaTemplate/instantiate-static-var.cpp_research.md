# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-static-var.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-static-var.cpp`
Purpose: covers static data member initialization in class templates, out-of-line definitions, constant-expression failures, `typeid`/destructor-triggered instantiation, array-bound references to string static members, and specialization differences. Key symbols are `X<T,Divisor>::value`, `Y<float>`, `Z<T>::value`, `Y1`, `Y2`, `StaticVarWithTypedefString`, and `ArrayBound::Foo/Bar`; integration is static storage member instantiation and constant evaluation, with risk in late array-bound mismatches and target-specific `constexpr` rules.
