# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-type.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-type.cpp`
Exercises template instantiation of GNU `typeof` in both type and expression forms. Key symbols are `X<T>::typeof_type`, `X<T>::typeof_expr`, overload set `f(int)` / `f(...)`, and the `rdar13094134::X` local typedef that intentionally references unknown `Y`; it depends on `%clang_cc1 -verify` and Clang `typeof` support. Integration role is semantic regression coverage for dependent `typeof` substitution and deferred diagnostics; risk is diagnostic wording / timing changing around dependent lookup inside local anonymous structs.
