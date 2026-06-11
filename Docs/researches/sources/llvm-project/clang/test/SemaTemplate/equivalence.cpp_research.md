# Research: sources/llvm-project/clang/test/SemaTemplate/equivalence.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/equivalence.cpp`
Purpose: verifies that expression profiling / canonicalization for dependent trailing-return types treats post-increment/decrement consistently before and after overload resolution rewrites. Key symbols are `PostIncDec::inc` and `dec`; integration is redeclaration detection, with risk in AST profiling producing distinct signatures for semantically identical dependent expressions.
