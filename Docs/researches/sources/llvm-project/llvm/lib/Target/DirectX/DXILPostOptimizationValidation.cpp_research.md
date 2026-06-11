# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILPostOptimizationValidation.cpp

Source group: `group-006499-a092816906e2`
Grouped report: `Docs/researches/groups/group-006499-a092816906e2_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILPostOptimizationValidation.cpp`
- Purpose: validates optimized-but-not-yet-lowered DXIL-related IR/resource state and emits diagnostics for invalid resource bindings or root-signature mismatches.
- Important symbols: `reportInvalidDirection`, `reportOverlappingBinding`, `validateRootSignature`, `reportRegNotBound`, `reportInvalidHandleTyError`, `tripleToVisibility`, `getEnvironmentDenyFlagMask`, and `reportErrors`.
- Dependencies: reads `DXILResourceAnalysis`, `DXILResourceBindingAnalysis`, `RootSignatureAnalysis`, `DXILMetadataAnalysis`, and `DXILResourceTypeAnalysis`; uses DXBC root-signature enums and structures.
- Integration role: defensive validation pass between optimization and final lowering/serialization, checking that resource metadata and root signature metadata remain coherent after transforms.
- Risks: diagnostics rely on analyses being up to date and on sorted/consistent resource lists; there is at least one suspicious condition in `reportInvalidDirection` (`if (!CI && ...)`) that would dereference `CI` when null.
- Study notes: this file is a good map of policy constraints: no overlapping bindings, root descriptors for SRV/UAV must be raw/structured, shader-stage deny flags must not conflict with actual bindings, and missing root-signature bindings are surfaced here.
