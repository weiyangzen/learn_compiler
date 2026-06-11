# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUExportClustering.cpp

Source group: `group-006431-b65bf9aab370`
Grouped report: `Docs/researches/groups/group-006431-b65bf9aab370_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUExportClustering.cpp`
Purpose: DAG scheduling mutation that clusters shader export instructions and prefers position exports early.  
Key symbols/config: local `ExportClustering` mutation, helpers `isExport`, `isPositionExport`, `sortChain`, `buildCluster`, `removeExportDependencies`, and factory `createAMDGPUExportClusteringDAGMutation`.  
Dependencies/integration: uses `ScheduleDAGInstrs`, `SUnit` edges (`Barrier`, `Cluster`, `Artificial`), `SIInstrInfo::isEXP`, and AMDGPU export target operands.  
Risks/study notes: mutation removes existing export barrier deps, then reconstructs ordering/cluster edges; correctness depends on copying non-export dependencies to the chain head so computation is not interleaved into clustered exports.
