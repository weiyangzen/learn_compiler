# Research: sources/llvm-project/clang/test/SemaTemplate/extern-templates.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/extern-templates.cpp`
Purpose: covers `extern template` suppression/instantiation behavior for class templates, member functions, nested classes, and static members across MS and non-MS targets. Key symbols are `X0`, `X1`, `Inner::g`, and `static_const_member::A`; integration is explicit-instantiation declaration semantics, with ABI/build relevance because `extern template` controls codegen emission boundaries.
