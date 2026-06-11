# Research: sources/llvm-project/clang/test/SemaCXX/invalid-instantiated-field-decl.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/invalid-instantiated-field-decl.cpp`
Purpose: tests template instantiation diagnostics for an invalid dependent field type and incomplete element type affecting array size computation. Symbols/config: `SmallVectorImpl`, `SmallVector`, missing member type `U`, forward-declared `CallSite`, and `InlineFunctionInfo`. Dependencies/integration: semantic instantiation notes should point back through the dependent base/member chain. Risks/study: combines two failure causes in one template (`no type named 'U'` and `sizeof` incomplete type), which is useful for recovery stability.
