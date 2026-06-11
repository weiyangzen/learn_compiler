# Research: sources/llvm-project/clang/test/SemaTemplate/fun-template-def.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/fun-template-def.cpp`
Purpose: verifies that non-dependent constructs in function templates are checked immediately while dependent ones are deferred, across casts, `new`, `delete`, `typeid`, `offsetof`, `__alignof`, and return-type deduction-like contexts. Key symbols are `f1`, `f2`, `GH138657`, `GH115725`, and `GH138731`; integration is core function-template semantic analysis, with risk in premature instantiation or missed hard errors in non-dependent expressions.
