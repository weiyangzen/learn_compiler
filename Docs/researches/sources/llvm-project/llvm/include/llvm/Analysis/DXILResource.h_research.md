# Research: sources/llvm-project/llvm/include/llvm/Analysis/DXILResource.h

Source group: `group-006157-66d4ecd9bbca`
Grouped report: `Docs/researches/groups/group-006157-66d4ecd9bbca_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/DXILResource.h`
- Purpose: rich DXIL/HLSL resource analysis layer covering target extension types, resource type classification, resource instance extraction, binding analysis, and legacy/new-PM wrappers.
- Important symbols: target extension wrappers (`RawBufferExtType`, `TypedBufferExtType`, `TextureExtType`, `MSTextureExtType`, `FeedbackTextureExtType`, `CBufferExtType`, `SamplerExtType`, `AnyResourceExtType`, `LayoutExtType`, `PaddingExtType`); semantic summaries `dxil::ResourceTypeInfo` and `dxil::ResourceInfo`; maps/analyses `DXILResourceTypeMap`, `DXILResourceMap`, `DXILResourceBindingInfo` and their passes.
- Dependencies/integration: depends on HLSL binding logic, DXIL ABI enums, IR target extension types, module metadata, `DataLayout`, and call-based resource creation patterns. It bridges frontend-emitted DXIL resource handles/bindings to backend-consumable structured metadata.
- Risks: much of the analysis hinges on recognizing specific resource-binding call patterns and target extension type parameters; ambiguous handle provenance can produce multiple candidate `ResourceInfo`s. Binding overlap and counter-direction analysis are explicitly tracked because they can be invalid or unresolved.
- Study notes: there are three conceptual layers: type decoding (`DXILResourceTypeMap`), concrete resource instance discovery (`DXILResourceMap`), and register-space allocation/conflict analysis (`DXILResourceBindingInfo`).
