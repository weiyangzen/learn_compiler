# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-requires-expr.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-requires-expr.cpp`
Purpose: large diagnostic-focused suite for instantiated requires-expressions: local parameters, packs, type requirements, simple/compound requirements, return-type requirements, nested requirements, and several regressions. Key symbols are `false_v<requires ...>` helpers plus namespaces `type_requirement`, `expr_requirement`, `nested_requirement`, `GH84020`, `GH110785`, `GH184562`, and `SusbtitutionFailureInArguments1`; integration is raw instantiated-printing of requires-expressions, with risk in substitution-failure reporting and sugared type preservation.
