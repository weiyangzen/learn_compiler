# Research: sources/llvm-project/clang/lib/AST/CXXInheritance.cpp

Source group: `group-004826-9ba74e5a7bb1`
Grouped report: `Docs/researches/groups/group-004826-9ba74e5a7bb1_research.md`

## `sources/llvm-project/clang/lib/AST/CXXInheritance.cpp`

Purpose: implements C++ inheritance graph queries on `CXXRecordDecl` and path-tracking in `CXXBasePaths`, including base reachability, ambiguity detection, member-name lookup through bases, final overrider computation, and indirect primary virtual base discovery.

Important symbols/configuration:
- `CXXBasePaths::isAmbiguous`, `clear`, `swap` manage recorded inheritance traversal state.
- `CXXRecordDecl::isDerivedFrom`, `isVirtuallyDerivedFrom`, `isProvablyNotDerivedFrom`, `forallBases`, `lookupInBases` are the main public hierarchy queries.
- `CXXRecordDecl::FindBaseClass` and `FindVirtualBaseClass` are small match predicates used during traversal.
- `OverridingMethods` and `FinalOverriderCollector` build `CXXFinalOverriderMap` for virtual dispatch analysis.
- `getIndirectPrimaryBases` / `AddIndirectPrimaryBases` use `ASTRecordLayout` to recover virtual primary-base relationships.

Dependencies:
- Heavy use of AST declarations/types: `DeclCXX.h`, `Type.h`, `DeclTemplate.h`, `RecordLayout.h`.
- Uses canonicalization (`getCanonicalDecl`, `getCanonicalType`) to make equality and caching stable.
- Relies on LLVM containers (`DenseMap`, `SmallVector`) for per-traversal state and override maps.

Integration role:
- Core support for semantic analysis and layout/vtable reasoning elsewhere in Clang.
- `lookupInBases` is the central recursive engine; callers vary behavior via flags on `CXXBasePaths` and predicates.
- Dependent-base handling is explicitly integrated with template rules via `LookupInDependent` and `isCurrentInstantiation`.

Risks:
- `lookupInBases` mixes traversal, ambiguity accounting, access propagation, dependent-type handling, and path recording; regressions here can affect name lookup, access control, and template semantics simultaneously.
- The ambiguity filtering after traversal is explicitly `O(N^2)`.
- `getFinalOverriders` contains a FIXME about reading `Overriding` during `remove_if`, which is a maintainability/correctness hotspot.

Study notes:
- Read `lookupInBases` first; most other APIs are thin wrappers over it.
- Track three independent concerns during traversal: subobject counting, recorded path state, and dependent/virtual-base special cases.
- The final overrider logic is recursive over bases, but caches virtual-base results to avoid repeated walks.
