# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-sizeof.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-sizeof.cpp`
Purpose: verifies instantiation behavior inside `sizeof`, including VLA notes and unevaluated references to non-static data members in dependent contexts. Key symbols are `f(T n)`, `M<T>::m`, `M<T>::f`, and `bar<T>::foo::array`; integration is unevaluated-context handling, with risk in building the wrong kind of expr for member references without `this`.
