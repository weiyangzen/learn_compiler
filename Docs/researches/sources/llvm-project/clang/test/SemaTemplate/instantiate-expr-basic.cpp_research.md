# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-expr-basic.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-expr-basic.cpp`
Purpose: basic positive smoke test that trivial expression node kinds instantiate cleanly inside templates. Key symbols are literals, `__func__`, `nullptr`, and `__null` in `S<T>::f`; integration is broad AST-node coverage.
