# Research: sources/llvm-project/clang/lib/Sema/SemaDeclAttr.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/Sema/SemaDeclAttr.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaDeclAttr.cpp/chunk-f74c0e6e41fa-00001-of-00002_research.md` |
| 2 | 262144-319482 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaDeclAttr.cpp/chunk-f74c0e6e41fa-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-f74c0e6e41fa-00001-of-00002`

## `sources/llvm-project/clang/lib/Sema/SemaDeclAttr.cpp`

Partial chunk of Clang semantic analysis for declaration attributes. This file validates parsed attributes, emits diagnostics, merges/replaces existing semantic attributes, and attaches final `Attr` nodes to `Decl` objects using `D->addAttr(...)`.

Purpose:
- Implements many `handle*Attr` routines for declaration attributes: thread-safety, availability, visibility, alignment, ABI/calling convention, CUDA/HIP/OpenCL, sanitizer, format checking, ownership, Microsoft attributes, target multiversioning, section/code segment placement, and more.
- Provides reusable `Sema` helpers such as `checkStringLiteralArgumentAttr`, `CheckCallingConvAttr`, `AddAlignedAttr`, `mergeAvailabilityAttr`, `mergeVisibilityAttr`, `mergeDLLImportAttr`, etc.
- Converts parsed attribute arguments into checked AST-level semantic attributes.

Important symbols and behavior:
- `checkStringLiteralArgumentAttr(...)`: central string literal validation; also accepts identifier arguments in one overload with a fix-it hint.
- Thread-safety helpers: `checkAttrArgsAreCapabilityObjs`, `typeHasCapability`, `checkThreadSafetyAttrSubject`, `checkInstantiatedThreadSafetyAttrs`.
- Availability handling: `handleAvailabilityAttr`, `mergeAvailabilityAttr`, `mergeAndInferAvailabilityAttr`, `shouldInferAvailabilityAttribute`; includes Darwin/XROS/watchOS/tvOS/Mac Catalyst inference and version remapping.
- ABI/linkage/codegen-sensitive handlers: `handleAliasAttr`, `handleIFuncAttr`, `handleTLSModelAttr`, `handleSectionAttr`, `handleCodeSegAttr`, `handleCodeModelAttr`, `handleTargetAttr`, `handleTargetClonesAttr`, `handleCPUSpecificAttr`.
- Alignment/type-layout handlers: `handlePackedAttr`, `AddAlignedAttr`, `AddAlignValueAttr`, `CheckAlignasUnderalignment`, `handleModeAttr`, `AddModeAttr`, `handleNoUniqueAddressAttr`, `handleRandomizeLayoutAttr`.
- Calling convention path: `CheckCallingConvAttr` maps parsed attrs to `CallingConv`, validates against `TargetInfo`, handles CUDA/SYCL auxiliary target checks, and caches the result on `ParsedAttr`.
- GPU/offload handlers: CUDA/HIP attributes such as `handleGlobalAttr`, `handleDeviceAttr`, `handleSharedAttr`, `handleLaunchBoundsAttr`, `handleClusterDimsAttr`, `CreateLaunchBoundsAttr`.
- Format checking: `handleFormatAttrCommon`, `handleFormatAttr`, `handleFormatMatchesAttr`, `mergeFormatAttr`, `mergeFormatMatchesAttr`.
- Conflict/merge patterns are common: existing attributes may be dropped, ignored, diagnosed, or merged depending on semantic compatibility.

Dependencies:
- Heavy integration with Clang AST/Sema infrastructure: `Decl`, `FunctionDecl`, `VarDecl`, `CXXRecordDecl`, `ParsedAttr`, `AttributeCommonInfo`, `ASTContext`, `TargetInfo`, diagnostics, type system, and expression constant evaluation.
- Uses target-specific Sema adapters: `SemaARM`, `SemaX86`, `SemaRISCV`, `SemaPPC`, `SemaCUDA`, etc.
- Uses LLVM support utilities: `StringSwitch`, `APSInt`, `Triple`, Mach-O section parser, demangler, sorting/unique helpers.

Integration role:
- This is a semantic gate between parser-level attributes and AST/codegen-visible attributes.
- Many checks directly protect ABI/codegen correctness: calling conventions, section names, visibility, DLL import/export, packed/aligned layout, CUDA launch bounds, target multiversioning, alias/ifunc target marking, and machine modes.
- Diagnostics here define user-facing compiler behavior for invalid or conflicting attributes.

Risks:
- Attribute ordering matters in places, e.g. `reentrant_capability` requires prior `capability`.
- Merge logic can silently drop or replace attributes; changes risk redeclaration behavior regressions.
- Target-specific branches are dense and ABI-sensitive, especially Darwin availability inference, COFF/DLL behavior, CUDA/SYCL auxiliary targets, and calling convention validation.
- Several handlers deliberately defer checks for templates/dependent expressions; eager validation could change instantiation behavior.
- Some comments mark heuristic or incomplete behavior, such as smart-pointer thread-safety checks, `isKnownToAlwaysThrow`, transparent union ABI checks, and format/ownership analyzer integration.

Study notes:
- Track the common pattern: validate arity and argument types, validate declaration subject, check target/language constraints, merge conflicts, then allocate an `Attr` in `S.Context`.
- For new attributes, look for an existing analogous `handle*Attr` plus `merge*Attr` pair.
- For ABI-relevant changes, inspect both diagnostics and downstream codegen assumptions; this file often encodes compatibility behavior rather than purely local validation.
- This chunk ends mid-`handleVTablePointerAuthentication`, so pointer-authentication handling is incomplete in the provided view.

### Chunk 2: `chunk-f74c0e6e41fa-00002-of-00002`

## `sources/llvm-project/clang/lib/Sema/SemaDeclAttr.cpp`

Partial chunk covering late attribute handling in Clang Sema.

**Purpose:** Implements semantic processing for declaration attributes: validating parsed attributes, merging duplicate-compatible attributes, dispatching each `ParsedAttr` kind to its handler, applying post-processing checks, and emitting delayed diagnostics after declaration parsing.

**Important symbols and behavior:**

- `Sema::mergeModularFormatAttr` / `handleModularFormat`
  - Validates `modular_format` arguments: first must be identifier, second and later must be string literals.
  - Rejects duplicate aspect strings.
  - Sorts aspects before storing.
  - Rejects conflicting duplicate attributes via `modularFormatAttrsEquiv`.

- `MustDelayAttributeArguments`
  - Decides whether attribute arguments must be delayed until template instantiation.
  - Relevant for attributes accepting expression packs or value-dependent expressions.

- `Sema::mergePersonalityAttr` / `handlePersonalityAttr`
  - Ensures `personality` attribute argument refers to a `FunctionDecl`.
  - Drops and replaces mismatched existing personality attributes after diagnostics.

- `ProcessDeclAttribute`
  - Central dispatch point for a single declaration attribute.
  - Handles invalid, ignored, unknown, target-inapplicable, C++11/C23 appertainment, HLSL incompatibility, delayed arguments, common feature checks, and type-attribute fallback.
  - Large switch maps `ParsedAttr::AT_*` values to target-specific or generic handlers.
  - Integrates target/language subsystems: `S.ARM()`, `S.X86()`, `S.AMDGPU()`, `S.AVR()`, `S.BPF()`, `S.Wasm()`, `S.ObjC()`, `S.SYCL()`, `S.OpenCL()`, `S.HLSL()`, `S.Swift()`.

- `Sema::ProcessDeclAttributeList`
  - Applies a list of attributes, then performs cross-attribute validation.
  - Checks `weakref` requires `alias`.
  - Validates OpenCL/AMDGPU kernel-only attributes.
  - Restricts CUDA/HIP deduction guide target attributes.
  - Rejects constructor/destructor attributes on CUDA device code unless allowed.
  - Revalidates Objective-C designated initializers after all attrs are processed.

- `Sema::ProcessDeclAttributes`
  - Applies attributes from multiple declarator locations in source order.
  - Handles legacy “sliding” of some standard attributes from decl position to decl-spec/type processing.
  - Adds pragma attributes and API-note-derived attributes afterward.

- `Sema::DiagnoseUnknownAttribute`
  - Produces unknown-attribute diagnostics.
  - Supports corrected scope/name suggestions and fix-its.

- `DeclClonePragmaWeak`, `DeclApplyPragmaWeak`, `ProcessPragmaWeak`
  - Implements `#pragma weak`.
  - Can clone extern C function/variable declarations and attach implicit `AliasAttr` / `WeakAttr`.
  - Inserts cloned decls into translation-unit scope.

- Delayed diagnostics:
  - `isForbiddenTypeAllowed`
  - `handleDelayedForbiddenType`
  - `Sema::PopParsingDeclaration`
  - `Sema::redelayDiagnostics`
  - These emit or suppress delayed availability, access, and forbidden-type diagnostics after declaration parsing succeeds.

- Late attribute actions:
  - `Sema::ActOnCleanupAttr`
    - Verifies cleanup function parameter compatibility with pointer-to-variable type.
  - `Sema::ActOnInitPriorityAttr`
    - Requires the target variable’s element/base type to be a record type.

**Dependencies visible in chunk:**

- Clang AST/Sema types: `Decl`, `NamedDecl`, `FunctionDecl`, `VarDecl`, `ParmVarDecl`, `DeclaratorDecl`, `TypeAliasDecl`, `CXXDeductionGuideDecl`, `ObjCMethodDecl`, `DelayedDiagnosticPool`.
- Attribute classes: many generated `*Attr` classes such as `ModularFormatAttr`, `PersonalityAttr`, `WeakRefAttr`, `AliasAttr`, `CUDADeviceAttr`, `ReqdWorkGroupSizeAttr`, `UnavailableAttr`, `CleanupAttr`, `InitPriorityAttr`.
- LLVM utilities: `StringRef`, `ArrayRef`, `MutableArrayRef`, `SmallVector`, `DenseSet`, `llvm::sort`, `llvm::equal`.
- Diagnostics: extensive use of `diag::*` IDs and `Sema::Diag`.
- Target/language option state from `LangOpts`, `TargetInfo`, and target-specific Sema helper objects.

**Integration role:**

This chunk is the main semantic routing layer between parsed attribute syntax and AST attribute attachment. It bridges generic parsing (`ParsedAttr`) with target-specific semantic validation, AST mutation via `addAttr`, delayed template-dependent handling, pragma/API-note integration, and declaration-level consistency checks that cannot be expressed locally on a single attribute.

**Risks and sharp edges:**

- `ProcessDeclAttribute` is a very large switch; adding attributes requires correct placement plus awareness of common checks, type-attribute fallback, target gating, and delayed-argument behavior.
- Attribute processing order is significant, especially for Objective-C method family/designated initializer logic and source-order application in `ProcessDeclAttributes`.
- Legacy sliding behavior for standard/type attributes is compatibility-sensitive.
- Some checks are explicitly marked FIXME because they should be TableGen-driven but are manually enforced here.
- `DeclClonePragmaWeak` has FIXME notes around declaration checking, mangling, qualifier info, and declaration context.
- CUDA/HIP, OpenCL, AMDGPU, HLSL, Objective-C, Swift, and ABI/calling-convention attributes all meet in this dispatcher, so changes can affect multiple language modes or targets.

**Study notes:**

- Start with `ProcessDeclAttributes` for attribute source ordering.
- Then follow `ProcessDeclAttributeList` for cross-attribute validation.
- Use `ProcessDeclAttribute` as the central map from `ParsedAttr::AT_*` enum values to concrete semantic handlers.
- For a new attribute, study whether it is decl-only, type-like, target-specific, delayed-template-sensitive, or requires merge/conflict behavior.
- For ABI/binary-relevant behavior, focus on calling convention cases, weak/alias handling, `visibility`, `section`, `target`, `code_model`, CUDA/OpenCL/AMDGPU kernel attributes, Swift parameter ABI attrs, and `personality`.
