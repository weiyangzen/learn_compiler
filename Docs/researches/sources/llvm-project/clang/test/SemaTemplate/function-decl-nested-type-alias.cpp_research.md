# Research: sources/llvm-project/clang/test/SemaTemplate/function-decl-nested-type-alias.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/function-decl-nested-type-alias.cpp`
Purpose: crash regression for a substituted alias that turns a declaration into an invalid function declaration rather than a variable declaration. Key symbols are `Type<A>` and `Func<float>`; integration is parser/Sema interaction after alias substitution, with risk in malformed function-type creation.
