# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-overload-candidates.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-overload-candidates.cpp`
Purpose: checks that overload resolution only instantiates the chosen candidate, but that chosen candidates with dependent return types or complete-type requirements are still instantiated. Key symbols are overload set `f`, `S_ : S<T>`, `X<void>::f`, and `PR13098::B`; integration is overload-resolution/instantiation boundary, with risk in over-instantiating rejected candidates.
