# Research: sources/llvm-project/clang/lib/AST/VTTBuilder.cpp

Source group: `group-004841-7399285234f2`
Grouped report: `Docs/researches/groups/group-004841-7399285234f2_research.md`

## `sources/llvm-project/clang/lib/AST/VTTBuilder.cpp`

Purpose: builds Itanium C++ ABI VTT layout data for classes with virtual bases. A VTT is modeled as a sequence of `VTTComponent`s plus bookkeeping for sub-VTT starts and secondary virtual pointer indices.

Important symbols/configuration:
- `VTTBuilder::VTTBuilder` seeds layout with `LayoutVTT(BaseSubobject(MostDerivedClass, 0), false)`.
- `AddVTablePointer` appends either a fully described `VTTComponent(VTableIndex, Base)` or a placeholder when `GenerateDefinition == false`; it also records `SecondaryVirtualPointerIndices` for the primary VTT.
- `LayoutVTT` is the main driver:
  - returns early if the current class has no virtual bases,
  - records `SubVTTIndices` for non-primary sub-VTTs,
  - allocates a `VTTVTable` entry,
  - appends primary vtable pointer, secondary VTTs, secondary virtual pointers, and for the primary VTT also virtual-base VTTs.
- `LayoutSecondaryVTTs` recurses through non-virtual direct bases.
- `LayoutSecondaryVirtualPointers` implements the Itanium ABI rule for bases with virtual bases or reachable along a virtual path, skipping non-dynamic bases and non-virtual primary bases.
- `LayoutVirtualVTTs` walks virtual bases once using `VisitedVirtualBasesSetTy`.

Dependencies:
- AST/layout primitives: `ASTContext`, `ASTRecordLayout`, `BaseSubobject`, `CharUnits`, `CXXRecordDecl`.
- Data definitions live in `clang/AST/VTTBuilder.h`; this file is pure builder logic.

Integration role:
- Produces construction-time vtable table layout metadata used later by codegen / ABI machinery for classes with virtual inheritance under Itanium rules.

Risks:
- Correctness depends on subtle ABI distinctions: primary vs secondary VTTs, morally virtual bases, and visited-virtual-base deduplication.
- Offsets are recomputed from `ASTRecordLayout` at each step; any mismatch between layout assumptions and ABI rules would corrupt emitted VTT indices.
- `GenerateDefinition` changes payload shape while preserving layout size, so consumers must distinguish placeholder vs fully populated components.

Study notes:
- Follow `LayoutVTT` first; everything else exists to populate its four phases.
- The two dedup mechanisms matter: one for `SubVTTIndices`/primary tracking, one for visited virtual bases during recursive walks.
- This file is much smaller than `VTableBuilder.cpp`; it is a focused VTT topology builder, not a full vtable/thunk engine.
