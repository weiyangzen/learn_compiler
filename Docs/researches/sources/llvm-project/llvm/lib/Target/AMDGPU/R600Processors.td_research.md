# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600Processors.td

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600Processors.td`
Purpose: TableGen source defining R600-family subtarget features and processor entries. Important symbols: fetch-clause features (`FeatureFetchLimit8/16`), encoding/ISA toggles (`FeatureR600ALUInst`, `FeatureCaymanISA`, `FeatureCFALUBug`, `FeatureVertexCache`, `FeatureMadMacF32Insts`), generation groupings (`FeatureR600`, `FeatureR700`, `FeatureEvergreen`, `FeatureNorthernIslands`), and `Processor<...>` records for GPUs from `r600` through `turks`. Integration/risk: drives `R600GenSubtargetInfo`; processor feature composition affects scheduler limits, instruction predicates, wavefront size, and bug workarounds, so mismatched feature sets change both legality and performance.
