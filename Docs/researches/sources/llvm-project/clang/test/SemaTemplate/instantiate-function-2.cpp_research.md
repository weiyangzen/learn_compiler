# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-function-2.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-function-2.cpp`
Purpose: smaller function instantiation set for constructors, local typedefs, `used` attribute instantiation, function-variable templates, alias-tag definitions, and delayed member calls. Key symbols are `S<T>`, `PR7184::f`, `UsedAttr::foo`, `PR9654::f`, `AliasTagDef::f`, and `rdar15464547::B`; integration is body instantiation plus attribute-forced emission.
