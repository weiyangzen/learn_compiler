# Research: sources/llvm-project/llvm/include/llvm/Analysis/DXILMetadataAnalysis.h

Source group: `group-006157-66d4ecd9bbca`
Grouped report: `Docs/researches/groups/group-006157-66d4ecd9bbca_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/DXILMetadataAnalysis.h`
- Purpose: analysis wrappers for extracting DXIL module metadata such as versions, shader profile, validator version, and entry properties.
- Important symbols: `dxil::EntryProperties`, `dxil::ModuleMetadataInfo`, new-PM `DXILMetadataAnalysis`, printer pass, and legacy `DXILMetadataAnalysisWrapperPass`.
- Dependencies/integration: depends on DXIL target triples/version tuples and module/function pass infrastructure; serves HLSL/DXIL backends and diagnostics.
- Risks: metadata is summarized into a compact struct, so consumers needing raw metadata nodes must look elsewhere. Accuracy depends on module metadata conventions matching DXIL expectations.
- Study notes: the main payload is `ModuleMetadataInfo::EntryPropertyVec`, which captures per-entry shader-stage/thread/wave properties.
