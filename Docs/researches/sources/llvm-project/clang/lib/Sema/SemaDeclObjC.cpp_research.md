# Research: sources/llvm-project/clang/lib/Sema/SemaDeclObjC.cpp

Source group: `group-004967-ee39f86cb6ae`
Grouped report: `Docs/researches/groups/group-004967-ee39f86cb6ae_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaDeclObjC.cpp`
Purpose: main Objective-C semantic-analysis implementation in Clang Sema. It validates ObjC declarations and definitions across interfaces, protocols, categories, implementations, ivars, methods, ARC rules, direct methods, type parameters, protocol conformance, method overriding, and global selector/method-pool behavior.

Important symbols/configuration:
- Core entry points include `ActOnStartClassInterface`, `ActOnStartProtocolInterface`, `ActOnStartCategoryInterface`, `ActOnStartClassImplementation`, `ActOnMethodDeclaration`, `ActOnIvar`, `ActOnAtEnd`, and `ActOnStartOfObjCMethodDef`.
- ARC-specific enforcement centers on `CheckARCMethodDecl`, `checkInitMethod`, `checkMethodFamilyMismatch`, `inferObjCARCLifetime`, `AdjustParameterTypeForObjCAutoRefCount`, plus ARC diagnostics for consumed/retained/noescape/nullability mismatches.
- Override/type compatibility logic is split across `CheckObjCMethodOverrides`, `OverrideSearch`, `CheckMethodOverrideReturn`, `CheckMethodOverrideParam`, `MatchTwoMethodDeclarations`, `isObjCTypeSubstitutable`, and `mergeInterfaceMethodToImpl`.
- ObjC generics/type-parameter handling is implemented by `actOnObjCTypeParam`, `actOnObjCTypeParamList`, `checkTypeParamListConsistency`, and `actOnObjCTypeArgsOrProtocolQualifiers`.
- Selector/global-pool infrastructure includes `AddMethodToGlobalPool`, `CollectMultipleMethodsInGlobalPool`, `LookupMethodInGlobalPool`, `DiagnoseMultipleMethodInGlobalPool`, `SelectorsForTypoCorrection`, and external-source hooks `ReadMethodPool` / `updateOutOfDateSelector`.
- Behavior is heavily gated by `LangOptions`: `ObjCAutoRefCount`, `ObjCInferRelatedResultType`, `ObjCRuntime.isFragile()/isNonFragile()/isNeXTFamily()`, `ObjCWeak`, `ObjCWeakRuntime`, `Modules`, target triple/OS version, and GC mode.

Dependencies:
- Uses a broad cross-section of Clang AST/Sema types: `ObjC*Decl`, `TypeSourceInfo`, `DeclSpec`, `Scope`, `InitializationSequence`, diagnostics, typo correction, availability checking, and ASTContext subtype/compatibility utilities.
- Integrates with external AST loading through `ExternalSource` for method pools and referenced selectors.
- Relies on diagnostics enums and attribute classes (`NSReturnsRetainedAttr`, `ObjCDirectAttr`, `ObjCRequiresSuperAttr`, `UnavailableAttr`, etc.) to encode semantic outcomes into the AST.

Integration role:
- This file is the semantic bridge between parsed Objective-C syntax and Clang’s typed ObjC AST. It annotates declarations, merges redeclarations/interface-vs-implementation info, populates global method lookup structures used later for message-send checking, and enforces target/runtime-specific ObjC rules before codegen.
- It also prepares ABI-relevant state: ivar layout invalidation/reset, constructor/destructor ivar initializers for C++, pointer-auth qualified ivars, method-family ownership conventions, and variable-sized ivar diagnostics that affect object layout validity.

Risks:
- Very stateful: correctness depends on current decl context, scope chains, global method pool contents, and deferred container-finalization in `ActOnAtEnd`.
- Multiple overlapping lookup paths exist for methods (interface, category, implementation, superclass, protocol, global pool, external source); subtle regressions can arise from redeclaration merging or direct-method clash handling.
- ARC and nullability propagation are spread across several helpers; changes can silently alter override compatibility or ownership diagnostics.
- ObjC generics/protocol qualifier disambiguation (`actOnObjCTypeArgsOrProtocolQualifiers`) has complex typo-recovery and dual-resolution paths, making it easy to introduce recovery-only bugs.
- Layout/ABI-sensitive checks (`CheckImplementationIvars`, variable-sized ivars, weak ivars, retainable flexible arrays) are mixed with general diagnostics, so semantic refactors can affect binary compatibility.

Study notes:
- Read in clusters: method declaration/override flow, container lifecycle (`ActOnStart*` to `ActOnAtEnd`), ARC ownership enforcement, and method-pool lookup.
- `OverrideSearch` is the key abstraction for understanding how Clang models ObjC overriding across classes, categories, protocols, and implementations.
- `MatchTwoMethodDeclarations` and `matchTypes` use both strict and loose strategies; this distinction drives duplicate detection versus multi-method-pool diagnostics.
- `ActOnAtEnd` is a critical consolidation point: duplicate-method checks, property processing, implementation-vs-interface matching, protocol completeness warnings, root-class checks, ivar-layout diagnostics, and top-level decl emission all converge there.
