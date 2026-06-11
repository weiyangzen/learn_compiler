# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUExportClustering.h

Source group: `group-006431-b65bf9aab370`
Grouped report: `Docs/researches/groups/group-006431-b65bf9aab370_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUExportClustering.h`
Purpose: Declares the export-clustering DAG mutation factory.  
Key symbols/config: `createAMDGPUExportClusteringDAGMutation()`.  
Dependencies/integration: plugs into scheduler mutation registration via `ScheduleDAGMutation`.  
Risks/study notes: header is intentionally tiny; all semantics are implementation-side.
