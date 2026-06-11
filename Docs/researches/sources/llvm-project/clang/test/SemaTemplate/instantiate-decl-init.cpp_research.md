# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-decl-init.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-decl-init.cpp`
Purpose: positive regression set for declaration initialization in templates, including copy/direct initialization, arrays of non-trivial types, and zero-initialization of aggregates. Key symbols are `oldstylemove`, `X1`, `f0`, `f1<2>`, and `PR20346::OpenFileSession`; integration is initialization AST preservation across instantiation.
