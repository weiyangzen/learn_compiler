# Research: sources/llvm-project/clang/lib/Sema/SemaObjCProperty.cpp

Source group: `group-004976-6cf9ef0ad813`
Grouped report: `Docs/researches/groups/group-004976-6cf9ef0ad813_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaObjCProperty.cpp`

Purpose: semantic analysis for Objective-C `@property`, `@synthesize`, and `@dynamic`. The file turns parsed property declarations into `ObjCPropertyDecl` / `ObjCPropertyImplDecl`, synthesizes accessor declarations, validates ARC/GC ownership rules, and diagnoses mismatches across interfaces, class extensions, categories, protocols, ivars, and implementations.

Important symbols/configuration:
- `getImpliedARCOwnership`, `deducePropertyOwnershipFromType`, `getOwnershipRule`, `OwnershipMask`: normalize property storage attributes into ARC lifetime expectations.
- `SemaObjC::ActOnProperty`, `CreatePropertyDecl`, `HandlePropertyInClassExtension`, `CheckObjCPropertyAttributes`: main declaration path. They derive defaults, reject illegal combinations, and materialize `ObjCPropertyDecl`.
- `SemaObjC::ActOnPropertyImplDecl`: main implementation path for `@synthesize` / `@dynamic`; resolves the backing ivar, synthesizes missing ivars in non-fragile runtimes, checks type/lifetime compatibility, and creates synthesized accessor stubs.
- `ProcessPropertyDecl`, `RedeclarePropertyAccessor`: synthesize or validate getter/setter method decls and push them into ObjC method lookup/global pools.
- `DiagnosePropertyMismatch`, `DiagnosePropertyAccessorMismatch`, `checkAtomicPropertyMismatch`, `checkARCPropertyImpl`: mismatch and ownership diagnostics.
- `DefaultSynthesizeProperties`, `DiagnoseUnimplementedProperties`, `AtomicPropertySetterGetterRules`, `DiagnoseOwningPropertyGetterSynthesis`, `diagnoseNullResettableSynthesizedSetters`: post-processing / implementation checks.
- Behavior is heavily gated by language/runtime options: `ObjCAutoRefCount`, `ObjCWeak`, `ObjCWeakRuntime`, GC mode, fragile vs non-fragile runtime, Objective-C++ (`CPlusPlus`), `PointerAuthObjcInterfaceSel`, and direct-dispatch support.

Dependencies:
- AST/decl/method/property/ivar types from `DeclObjC.h`, ObjC/C++ expr nodes from `ExprObjC.h` and `ExprCXX.h`, source/lexer/preprocessor utilities for attribute-location fix-its, and core `Sema` services such as type checking, assignment compatibility, initialization, diagnostics, API notes, and override checking.
- Integrates with protocol/superclass traversal APIs (`all_referenced_protocols`, `FindPropertyDeclaration`, `lookupInstanceVariable`, `collectPropertiesToImplement`) and AST construction APIs (`ObjCPropertyDecl::Create`, `ObjCPropertyImplDecl::Create`, `ObjCMethodDecl::Create`, `ObjCIvarDecl::Create`).

Integration role:
- This is the central semantic gate before ObjC properties become part of the AST and before codegen/autosynthesis can rely on consistent ownership, accessor signatures, ivar layout, and implementation bookkeeping.
- It also mutates declarations to restore invariants, e.g. propagating ownership or atomicity from prior declarations, defaulting ARC object properties to `strong`, or synthesizing implicit getter/setter declarations and synthesized ivars.

Risks / tricky behavior:
- Attribute normalization is intentionally lossy in places: `assign` and `unsafe_unretained` are treated equivalently by `getOwnershipRule`, and several paths overwrite user attributes to match inherited declarations.
- Class extension redeclarations are subtle: readonly-to-readwrite refinement is allowed, object types may narrow under specific ObjC pointer-conversion rules, and atomicity can be propagated implicitly.
- ARC ownership validation is spread across declaration-time and implementation-time checks; implicit ivar lifetime rewriting for private ivars in `checkARCPropertyImpl` is especially easy to miss.
- Autosynthesis logic depends on runtime mode and surrounding declarations; synthesized methods/ivars are added even after some diagnostics to suppress later cascades.
- `null_resettable`, `direct`, Objective-C++ copy/assignment synthesis, and pointer-auth handling add feature-specific branches that can affect ABI/codegen assumptions.

Study notes:
- Read in this order: `ActOnProperty` -> `CreatePropertyDecl` / `HandlePropertyInClassExtension` -> `ProcessPropertyDecl` -> `ActOnPropertyImplDecl`.
- Treat three consistency axes separately: storage ownership, atomicity, and accessor/type compatibility.
- Post-parse passes (`DefaultSynthesizeProperties`, `DiagnoseUnimplementedProperties`, `AtomicPropertySetterGetterRules`) are important; property semantics are not finished at initial declaration.
