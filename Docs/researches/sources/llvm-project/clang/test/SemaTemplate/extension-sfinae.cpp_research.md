# Research: sources/llvm-project/clang/test/SemaTemplate/extension-sfinae.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/extension-sfinae.cpp`
Purpose: verifies narrowing in `decltype(T{...})` participates in substitution failure rather than hard failure at the call site, with pedantic behavior variation. Key symbols are `cce_narrowing::f` and `short{123456}`; integration is list-initialization semantic checking inside substitution, with risk in emitting diagnostics at the wrong phase.
