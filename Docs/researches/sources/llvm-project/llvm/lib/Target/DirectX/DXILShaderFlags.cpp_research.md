# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILShaderFlags.cpp

Source group: `group-006499-a092816906e2`
Grouped report: `Docs/researches/groups/group-006499-a092816906e2_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILShaderFlags.cpp`
- Purpose: computes per-function and module-wide DXIL shader feature/module flags from IR instructions, resource usage, metadata, and call-graph propagation.
- Important symbols: `hasUAVsAtEveryStage`, `checkWaveOps`, `checkDoubleExtensionOps`, `isOptimizationDisabled`, `checkIfStatusIsExtracted`, `ModuleShaderFlags::updateFunctionFlags`, `gatherGlobalModuleFlags`, `initialize`, and `ComputedShaderFlags::print`.
- Dependencies: uses `DXILResourceAnalysis`, `DXILResourceTypeAnalysis`, `DXILMetadataAnalysis`, `CallGraph` SCC traversal, DirectX intrinsics, and `DXContainerConstants.def` macro tables.
- Integration role: feeds `DXILTranslateMetadata` with the bitmasks that become DXIL entry-property metadata and module flags, and also supports printer/debug output.
- Risks: logic is highly policy/version dependent, especially `ResMayNotAlias`, wave-size/validator interactions, and UAV counting rules for unbounded ranges; running it after DXIL op lowering is explicitly unsupported.
- Study notes: the analysis merges flags through SCCs so mutually recursive functions share the union of each other’s requirements; resource-load status-bit extraction is what triggers `TiledResources`, not just use of the intrinsic itself.
