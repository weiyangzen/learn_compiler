# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-member-template.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-member-template.cpp`
Purpose: broad coverage for member templates, nested class templates, dependent return types, invalid references/void uses, non-type template parameters of dependent type, and several older regressions. Key symbols are `X0::f0/f1`, `X1::Inner0`-`Inner4`, `X2`, `N0::X1`, `PR6239`, `PR7587`, `PR7669`, `PR8489`, and `rdar8986308`; integration is member-template instantiation and nested template argument substitution, with risk in out-of-line nested definitions and dependent NTTP legality.
