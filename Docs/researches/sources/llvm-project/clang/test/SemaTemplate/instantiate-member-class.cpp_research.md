# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-member-class.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-member-class.cpp`
Purpose: tests nested member-class instantiation, injected-class-name confusion, explicit out-of-line member-class definitions, alias-tag definitions, and dependent nested member errors. Key symbols are `PR8965::Y::Inner`, global `X<T>::C/D/E/F`, `test1::Registry`, `test2::A/B/C`, and `rdar10397846::A<N>::B::C`; integration is nested-class ownership and delayed member completion.
