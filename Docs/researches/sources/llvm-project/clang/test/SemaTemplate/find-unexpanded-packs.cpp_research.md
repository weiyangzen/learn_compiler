# Research: sources/llvm-project/clang/test/SemaTemplate/find-unexpanded-packs.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/find-unexpanded-packs.cpp`
Purpose: exercises unexpanded parameter-pack detection inside lambdas, local typedefs/aliases, using-decls, local classes, and alias-instantiated expressions. Key symbols are the `PackInside*` families and `HiddenPack`; integration is pack-expansion analysis in local/dependent scopes, with risk in losing pack-ness through aliases or over-reporting on names that already encode an unexpanded pack.
