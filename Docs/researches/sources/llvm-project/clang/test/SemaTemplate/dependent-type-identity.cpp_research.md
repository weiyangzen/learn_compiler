# Research: sources/llvm-project/clang/test/SemaTemplate/dependent-type-identity.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/dependent-type-identity.cpp`
Purpose: validates canonical type identity for dependent types per `[temp.type]`, especially for aliases, nested dependent types, and namespace qualification variants. Key symbols are `X1::f0`-`f8`, `N::X2`, and follow-up regressions like `PR18275` and `PR21289`; integration is via redeclaration equivalence and overload merging, with risk in canonicalization of dependent aliases and pack-expanded alias types.
