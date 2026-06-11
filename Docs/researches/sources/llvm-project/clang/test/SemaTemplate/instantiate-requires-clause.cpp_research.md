# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-requires-clause.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-requires-clause.cpp`
Purpose: exercises instantiation of requires-clauses using type packs, value packs, both clause positions, and dependent member expressions like `this` and invalid `U::foo`. Key symbols are `f1`, `f2`, `f3`, `S::f`, `S1::f`, `S2::f`, `S3::f`, and `S4::foo/goo`; integration is constraint substitution and note generation.
