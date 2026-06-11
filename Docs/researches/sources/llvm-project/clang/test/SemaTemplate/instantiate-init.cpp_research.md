# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-init.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-init.cpp`
Purpose: broad initialization-instantiation suite covering direct/copy construction, inherited constructors, static member initializers, array length deduction, default member initializers, list-init, returned temporaries, and inherited constructors with `initializer_list`. Key symbols are `f0`, `f1`, `PR6457::B`, `PR10001::S`, `PR7985::Description`, `PR13064::B/C`, `PR16903::fun`, `ReturnStmtIsInitialization::f`, `InitListUpdate::f`, and `RebuildStdInitList::f`; integration is initialization semantics across many forms, with risk in rebuilding original init syntax after substitution.
