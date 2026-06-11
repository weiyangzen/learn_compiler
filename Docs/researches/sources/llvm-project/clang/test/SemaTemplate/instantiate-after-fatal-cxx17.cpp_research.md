# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-after-fatal-cxx17.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-after-fatal-cxx17.cpp`
Purpose: ensures template-related constructor/deduction-guide instantiation does not continue after frontend has already hit fatal error limit. Key symbols are `A(T&, ...)` and deduction guide `A(const T&, const T&) -> A<T&>`; integration is fatal-error short-circuiting.
