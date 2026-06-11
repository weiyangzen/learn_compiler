# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-template-argument.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-template-argument.cpp`
Purpose: checks constraint normalization/subsumption and ambiguity when concept arguments involve NTTP expressions and `decltype(T)`-style dependent types, including pack cases. Key symbols are concepts `C1`/`C2` and the several `foo` overload sets in global, `case1`, `packs`, `case2`, and `case3`; integration is constraint comparison after template argument substitution, with risk in candidate subsumption ordering.
