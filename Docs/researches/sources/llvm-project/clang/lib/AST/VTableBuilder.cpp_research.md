# Research: sources/llvm-project/clang/lib/AST/VTableBuilder.cpp

Source group: `group-004841-7399285234f2`
Grouped report: `Docs/researches/groups/group-004841-7399285234f2_research.md`

## `sources/llvm-project/clang/lib/AST/VTableBuilder.cpp`

Purpose: computes C++ virtual table layouts and related thunk/offset metadata for both Itanium and Microsoft ABIs. This is the core AST-side layout engine behind `VTableLayout`, method slot indices, vcall/vbase offsets, thunk descriptions, construction vtables, vftables, and vbtable path metadata.

Important symbols/configuration:
- Shared helpers:
  - `BaseOffset` represents derived-to-base adjustment split into non-virtual and last-virtual-base pieces.
  - `FinalOverriders` precomputes final overrider mapping for every virtual method in every relevant base subobject, using `getFinalOverriders` plus explicit subobject offset maps.
  - `ComputeBaseOffset`, `ComputeReturnAdjustmentBaseOffset`, `FindNearestOverriddenMethod`, and override traversal utilities are reused throughout.
- Itanium path:
  - `VCallOffsetMap` deduplicates vcall offsets by virtual signature compatibility.
  - `VCallAndVBaseOffsetBuilder` emits negative-offset prefix components (`CK_VCallOffset`, `CK_VBaseOffset`) and records `VBaseOffsetOffsets`.
  - `ItaniumVTableBuilder` constructs whole vtable groups: primary table, secondary tables, virtual-base tables, address points, method slot indices, and thunk info. Core routines are `LayoutPrimaryAndSecondaryVTables`, `LayoutSecondaryVTables`, `AddMethods`, `ComputeThisAdjustments`, `DeterminePrimaryVirtualBases`, `LayoutVTablesForVirtualBases`.
  - `VTableLayout` stores final indices/components/thunks/address points and derives per-vtable address-point indices.
  - `ItaniumVTableContext` caches layouts and exposes queries like `getMethodVTableIndex`, `getVirtualBaseOffsetOffset`, `findOriginalMethod`, and construction-vtable creation.
- Microsoft path:
  - `VFTableBuilder` builds one vfptr-specific vftable, not a shared multi-address-point table.
  - `ComputeThisOffset` and `CalculateVtordispAdjustment` encode MSVC `this` adjustment and vtordisp/vbtable behavior.
  - `GroupNewVirtualOverloads` implements MSVC overload grouping/order rules.
  - `MicrosoftVTableContext::computeVTablePaths`, `rebucketPaths`, `computeFullPathsForVFTables`, and path-selection logic derive stable vbtable/vftable naming/ownership paths compatible with MSVC.
  - `computeVTableRelatedInformation`, `computeVBTableRelatedInformation`, `getMethodVFTableLocation`, `getVFTableLayout`, `getVBTableIndex` are the public cache/query layer.

Dependencies:
- AST class hierarchy and layout APIs: `CXXRecordDecl`, `CXXMethodDecl`, `CXXBasePaths`, `ASTRecordLayout`, `BaseSubobject`, `CharUnits`, `GlobalDecl`.
- ABI/target knobs: `TargetInfo`, `LangOptions` (`OmitVTableRTTI`, `RelativeCXXABIVTables`, `AppleKext`, `RTTIData`, dump flags).
- Diagnostics: emits errors for unexpected MS vftable components and ambiguous covariant-thunk path selection.
- LLVM containers/algorithms: `DenseMap`, `SetVector`, `SmallPtrSet`, `SmallSetVector`, formatting/sorting helpers.

Integration role:
- Central AST-side ABI layout engine feeding code generation and reflection-style queries for virtual dispatch structures.
- Bridges semantic override information and physical record layout into concrete slot numbers, address points, return/this adjustments, construction vtable layouts, and thunk inventories.

Risks:
- This file encodes two different ABIs with materially different invariants; regressions are likely when shared helpers are changed without checking both sides.
- Correctness hinges on subtle offset conventions: most-derived vs layout-class offsets, virtual-base-relative vs non-virtual-relative adjustments, address-point-relative indices, and construction-vtable special cases.
- Many behaviors are encoded from ABI prose and compiler compatibility observations rather than small local rules; comments document important non-obvious cases (primary-base sharing, unused overriders, vtordisp, MSVC path bucketing).
- Performance could degrade on large hierarchies because several algorithms recurse through bases and paths while using dense maps/vectors keyed by declarations and offsets.

Study notes:
- For Itanium, read in this order: `FinalOverriders` -> `VCallAndVBaseOffsetBuilder` -> `ItaniumVTableBuilder::LayoutPrimaryAndSecondaryVTables` -> `AddMethods` -> `ComputeThisAdjustments`.
- For Microsoft, read `computeVTablePaths` / `computeFullPathsForVFTables` before `VFTableBuilder::AddMethods`; table ownership/path selection is the hard part.
- The long comments are essential; they describe ABI invariants the code assumes and are part of the implementation logic, not just background.
