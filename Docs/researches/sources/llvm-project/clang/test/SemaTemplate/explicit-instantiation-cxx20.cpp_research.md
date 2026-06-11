# Research: sources/llvm-project/clang/test/SemaTemplate/explicit-instantiation-cxx20.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/explicit-instantiation-cxx20.cpp`
Purpose: tests explicit instantiation selection among constrained member overloads in C++20, including no viable candidate, ambiguity, and successful subsumption. Key symbols are concepts `C`/`D` and `a<T>::no_candidate/subsumes/ok/ok2/ambiguous`; integration is constraint satisfaction plus partial ordering for explicit instantiation, with risk in picking the wrong constrained overload.
