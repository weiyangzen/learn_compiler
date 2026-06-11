# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXContainerGlobals.cpp

Source group: `group-006498-bfdf92774216`
Grouped report: `Docs/researches/groups/group-006498-bfdf92774216_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXContainerGlobals.cpp`
- Purpose: `ModulePass` that emits DXContainer metadata blobs as private globals in named sections.
- Important symbols: `DXContainerGlobals`, helpers `getFeatureFlags`, `computeShaderHash`, `buildSignature`, `addRootSignature`, `addPipelineStateValidationInfo`, `addResourcesForPSV`, `buildContainerGlobal`.
- Dependencies: analyses for shader flags, root signatures, DXIL metadata, resource types/resources; binary structs from `DXContainer.h` and `DXContainerPSVInfo.h`.
- Integration role: packages backend analysis results into `dx.sfi0`, `dx.hash`, `dx.isg1`, `dx.osg1`, `dx.rts0`, and `dx.psv0` globals, then appends them to `llvm.compiler.used`.
- Behavior details: shader hash is MD5 of the `dx.dxil` global payload; root signatures are skipped for library profile; PSV resource bindings are derived from resource maps and type info.
- Risks/study notes: several paths are explicitly incomplete or hardcoded (`FIXME` for graphics signatures, TODO for richer PSV fields and atomic64 flags); code assumes one entry point in non-library/non-root-signature modules.
