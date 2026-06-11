# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-declref-ice.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-declref-ice.cpp`
Purpose: positive coverage for static const integral members and out-of-line definitions referenced in templates and array bounds without ICE/assertion failures. Key symbols are `x<i>::j`, `X0<T>::value`, and `X1<T>::value`; integration is constant-expression materialization of template static data.
