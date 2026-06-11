# Research: sources/llvm-project/clang/test/SemaTemplate/implicit-instantiation-1.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/implicit-instantiation-1.cpp`
Purpose: checks when function templates and member functions are instantiated versus remaining unevaluated in `sizeof`, especially for invalid operand combinations. Key symbols are `X::f/g` and free `add`; integration is implicit instantiation timing, with study note that `sizeof` of a call expression can avoid instantiating the body.
