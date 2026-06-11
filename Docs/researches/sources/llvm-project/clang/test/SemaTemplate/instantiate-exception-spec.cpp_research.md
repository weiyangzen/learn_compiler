# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-exception-spec.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-exception-spec.cpp`
Purpose: pre-C++11 dynamic-exception-spec counterpart, focusing on instantiation of `throw(T)` in function pointer conversions and incomplete-type rejection. Key symbols are `f1` and `f(void (*p)() throw(T))`; integration is exception-spec compatibility checking.
