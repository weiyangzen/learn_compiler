# Research: sources/llvm-project/clang/test/SemaTemplate/enum-bool.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/enum-bool.cpp`
Purpose: ABI/IR smoke test for scoped enum with underlying type `bool` used as a non-type template parameter. Key symbols are `enum E : bool`, `S<E>::Inner`, and explicit instantiation `S<A>`; integration is `-emit-llvm`, so the study note is that this guards frontend lowering and mangling/constant handling for unusual enum underlying types.
