# Research: sources/llvm-project/clang/lib/Sema/SemaSwift.cpp

Source group: `group-004980-c57574078c44`
Grouped report: `Docs/researches/groups/group-004980-c57574078c44_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaSwift.cpp`
Purpose: Swift-specific semantic checks in Clang Sema. This file validates and attaches Swift-facing attributes on declarations, especially naming/export attributes and ABI-related parameter annotations.

Important symbols/configuration:
- `SemaSwift::mergeNameAttr` resolves duplicate `SwiftNameAttr`s, diagnosing incompatible explicit names and replacing the old attr.
- `handleAttrAttr`, `handleBridge`, `handleName`, `handleAsyncName`, `handleNewType`, `handleError`, `handleAsyncAttr`, `handleAsyncError` parse `ParsedAttr` arguments, validate decl shape/type, and add the corresponding AST attrs.
- `DiagnoseName` and `validateSwiftFunctionName` are the main name validators. They enforce Swift spelling rules for functions/accessors/subscripts, count Swift parameters, handle `getter:` / `setter:` prefixes, allow qualified context names, and compare Swift parameter count against C/ObjC signatures.
- `AddParameterABIAttr` validates ABI-sensitive parameter attrs: `SwiftContext`, `SwiftAsyncContext`, `SwiftErrorResult`, `SwiftIndirectResult`.
- Static helpers encode type rules:
  - `isValidSwiftContextType`: pointer-like, default address space only.
  - `isValidSwiftIndirectResultType`: pointer/reference in default address space.
  - `isValidSwiftErrorResultType`: pointer/reference to unqualified pointer-like context type.
  - `isErrorParameter`: recognizes `NSError**` and `CFError**`.
  - `checkSwiftAsyncErrorBlock`: cross-validates `swift_async_error` against the completion-handler block signature selected by `swift_async`.

Dependencies:
- Core Sema/AST pieces: `Decl`, `ParmVarDecl`, `QualType`, `FunctionDecl`, `ObjCMethodDecl`, attribute AST classes, and `ParsedAttr`.
- Diagnostics via `DiagnosticSema.h`.
- ObjC-specific helpers through `SemaObjC` for `NSError`/`CFError` recognition.
- ABI validation depends on `LangAS::Default` and `ParameterABI` enum semantics.

Integration role:
- Sits on Clang’s attribute handling path for declarations exposed to Swift interop.
- Converts parsed source attributes into validated AST attrs consumed later by codegen, ABI lowering, and Swift importer behavior.
- Cross-checking between `swift_async` and `swift_async_error` makes this file an enforcement point for callback-based async bridging contracts.

Risks:
- Validation is heavily string/convention driven; subtle spelling differences or malformed compound Swift names produce diagnostics rather than structured recovery.
- Parameter-count heuristics in `DiagnoseName` intentionally tolerate some “out” pointer/reference transforms, which may hide mismatches in edge cases.
- ABI attr validators reject non-default address-space pointee types, so target/address-space extensions can fail here.
- `handleAsyncError` adds the attribute before cross-validation; invalid combinations are diagnosed, but the sequencing is worth checking if later passes assume fully valid attrs only.

Study notes:
- Read `validateSwiftFunctionName` first; it captures most of the Swift naming policy.
- The accessor/subscript rules are strict and special-cased: `self`, `newValue`, getter/setter parameter counts, and `subscript` naming all matter.
- The async path is split: `handleAsyncAttr` validates the completion-handler index/type, then `checkSwiftAsyncErrorBlock` validates error convention against the block’s parameter list.
- `AddParameterABIAttr` is the ABI-relevant core: it maps source-level parameter ABI markers to AST attrs after precise type-shape checks.
