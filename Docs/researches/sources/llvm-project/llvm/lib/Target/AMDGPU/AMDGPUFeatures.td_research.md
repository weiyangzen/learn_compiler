# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUFeatures.td

Source group: `group-006431-b65bf9aab370`
Grouped report: `Docs/researches/groups/group-006431-b65bf9aab370_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUFeatures.td`
Purpose: TableGen definitions for core AMDGPU subtarget features.  
Key symbols/config: boolean features like `FeatureFP64`, `FeatureFMA`; parameterized feature classes for flat offset bits, addressable LDS size, wavefront size, and generation (`SubtargetFeatureGeneration`).  
Dependencies/integration: feeds subtarget feature parsing and generated `GCNSubtarget` configuration; values here influence instruction legality/encoding decisions elsewhere.  
Risks/study notes: many features encode numeric properties as strings into generated subtarget fields, so renaming or mismatching numeric suffixes would affect command-line feature spelling and generated predicates.
