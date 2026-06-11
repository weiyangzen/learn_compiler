# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-non-dependent-types.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-non-dependent-types.cpp`
Purpose: ensures non-dependent types/names in templates are handled consistently at instantiation, including destructor syntax on non-class template arguments and pre-C++17 instantiation of referenced members. Key symbols are `X1<int>::member`, `instantiate<&X1<int>::member>`, and `C<Q, A>::f`; integration is non-dependent semantic checking plus destructor-name lookup.
