# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-abbreviated-template.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-abbreviated-template.cpp`
Purpose: checks instantiation of abbreviated function templates inside class templates, including constraint failure notes and a regression where no explicit `TemplateTypeParmDecl` exists (`id<void(T)>`). Key symbols are `S<T>::foo1`-`foo4`, `G<T...>::foo1/foo2`, and `g<int>`; integration is placeholder-parameter rewriting plus constraint instantiation.
