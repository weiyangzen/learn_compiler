# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILShaderFlags.h

Source group: `group-006499-a092816906e2`
Grouped report: `Docs/researches/groups/group-006499-a092816906e2_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILShaderFlags.h`
- Purpose: declares the bitfield container for shader flags, the module analysis that computes them, and associated printer/legacy wrapper passes.
- Important symbols: `ComputedShaderFlags` bitfield layout driven by `DXContainerConstants.def`, conversion helpers `getModuleFlags`, `getFeatureFlags`, `operator uint64_t`, `merge`, plus `ModuleShaderFlags`, `ShaderFlagsAnalysis`, and `ShaderFlagsAnalysisWrapper`.
- Dependencies: `DXILMetadataAnalysis`, LLVM function/pass APIs, and the DXContainer constants macro file.
- Integration role: defines the stable in-memory representation consumed by metadata translation and diagnostics.
- Risks and study notes: the bitfield schema is macro-generated, so changes in `DXContainerConstants.def` automatically affect layout and printed behavior; `ModuleShaderFlags` intentionally combines module-global and function-local properties in each per-function record.
