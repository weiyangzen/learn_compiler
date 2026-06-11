# Research: sources/llvm-project/llvm/lib/Analysis/DXILMetadataAnalysis.cpp

Source group: `group-006251-19bdb27b50c9`
Grouped report: `Docs/researches/groups/group-006251-19bdb27b50c9_research.md`

## `sources/llvm-project/llvm/lib/Analysis/DXILMetadataAnalysis.cpp`
- Purpose: extracts DXIL/HLSL-related module and entry-function metadata into a structured analysis result.
- Important symbols/configuration: `collectMetadataInfo` reads target-triple-derived DXIL/shader model info, named metadata `dx.valver`, and HLSL function attributes `hlsl.shader`, `hlsl.numthreads`, and `hlsl.wavesize`. Results are stored in `dxil::ModuleMetadataInfo` and `EntryProperties`. Both new-PM (`DXILMetadataAnalysis`) and legacy-PM (`DXILMetadataAnalysisWrapperPass`) interfaces are provided.
- Dependencies: depends on DXIL-specific types/namespaces, `Triple` helpers, IR metadata/attribute APIs, and legacy pass initialization.
- Integration role: gives downstream DXIL/HLSL passes a normalized view of shader-stage and execution-property metadata without re-parsing attributes/metadata repeatedly.
- Risks: parsing is assert-heavy rather than error-reporting; malformed `numthreads`/`wavesize` strings or unexpected metadata shapes are debug-time failures. `print()` emits via `dbgs()` in the wrapper pass rather than the provided stream, which is notable behavior.
- Study notes: the analysis is purely descriptive. The main logic is mapping target triple plus HLSL attributes into `ModuleMetadataInfo`, then exposing that through pass-manager wrappers and printers.
