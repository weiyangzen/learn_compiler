# Research: sources/llvm-project/llvm/lib/Analysis/DXILResource.cpp

Source group: `group-006252-77ffdf067254`
Grouped report: `Docs/researches/groups/group-006252-77ffdf067254_research.md`

## `sources/llvm-project/llvm/lib/Analysis/DXILResource.cpp`
- Purpose: implements DXIL resource typing/binding analysis over LLVM IR handle intrinsics, plus legacy/new PM wrappers and printer passes.
- Key symbols:
  - `ResourceTypeInfo` derives `ResourceClass`/`ResourceKind` from DXIL target extension handle types and exposes queries like `isUAV`, `getTyped`, `getStruct`, `getCBufferSize`.
  - `ResourceInfo` materializes globals/metadata/annotation words for a bound resource.
  - `DXILResourceMap` discovers `dx_resource_handlefrombinding` calls, deduplicates resources, assigns per-class record IDs, and infers counter direction from `dx_resource_updatecounter`.
  - `DXILResourceBindingInfo` computes overlap/implicit-binding information via `hlsl::BindingInfoBuilder`.
- Dependencies/integration:
  - Relies heavily on DXIL ABI enums/types from `DXILABI.h` and target extension types such as `TextureExtType`, `RawBufferExtType`, `CBufferExtType`.
  - Consumes LLVM IR intrinsics/metadata APIs and `DataLayout` for buffer sizes/strides.
  - Exposes both analysis-manager analyses and legacy pass wrappers.
- Important behavior/configuration:
  - `createElementStruct` synthesizes canonical struct names like `RWTexture2D<float4>`-style wrappers.
  - CBuffer handling strips `PaddingExtType` recursively; there is transitional support for `LayoutExtType`.
  - Resource metadata encodes DXIL tag/value extension properties and annotation bitfields.
- Risks/study notes:
  - `getElementTypeNameForTemplate(ElementType::U64)` returns `"uint32_t"`; this looks suspicious for template naming.
  - `createDXILResourceBindingWrapperPassPass()` returns `new DXILResourceWrapperPass()` instead of a binding wrapper; visible likely bug.
  - Several paths are intentionally partial: update-counter/use tracing only recognizes explicit binding handles, not implicit binding; many enums use `llvm_unreachable`.
  - Sorting/resource dedup compares with a dummy `DataLayout`, so ordering is structural rather than target-specific.
