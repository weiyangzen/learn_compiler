# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-expr-6.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-expr-6.cpp`
Purpose: codegen-only regression for overload resolution between a templated trailing-return overload and an ellipsis fallback, instantiated twice. Key symbols are `X::g`, `X::f(T) -> decltype(g(t))`, and `X::f(...)`; integration is `-emit-llvm-only`, guarding repeated instantiation/codegen stability.
