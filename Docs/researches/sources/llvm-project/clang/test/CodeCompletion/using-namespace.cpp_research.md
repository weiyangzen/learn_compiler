# Research: sources/llvm-project/clang/test/CodeCompletion/using-namespace.cpp

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/using-namespace.cpp`
Purpose: tests namespace completion after `using namespace`. Important symbols are nested/aliased namespaces `I1`, `I4`, `I5`, `N2`, `N4`; integration role is namespace-only candidate filtering; risk is ordinary-type leakage like `class N3`.
