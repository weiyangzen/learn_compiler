# Research: sources/llvm-project/clang/include/clang/Sema/SemaSwift.h

Source group: `group-004812-6b312b24d08c`
Grouped report: `Docs/researches/groups/group-004812-6b312b24d08c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaSwift.h`
Swift interop semantic hooks for validating and merging Swift-related attributes on Clang declarations. Core symbols are `mergeNameAttr`, the family of `handle*` attribute functions (`handleAsyncAttr`, `handleBridge`, `handleName`, `handleNewType`, etc.), `DiagnoseName`, and `AddParameterABIAttr`; together they cover source-level Swift naming/bridging metadata and ABI annotations. Dependencies are `ParsedAttr`, `SwiftNameAttr`, `AttributeCommonInfo`, `ParameterABI`, and `Decl`; integration is attribute semantic checking before these annotations affect imported Swift APIs or ABI lowering. Main risk is semantic drift between attribute spelling and actual Swift importer expectations, especially around name validation and async/error conventions.
