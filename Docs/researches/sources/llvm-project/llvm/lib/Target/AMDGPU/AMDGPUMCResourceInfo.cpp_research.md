# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMCResourceInfo.cpp

Source group: `group-006438-ba897a616267`
Grouped report: `Docs/researches/groups/group-006438-ba897a616267_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMCResourceInfo.cpp`
- Purpose: builds per-function MC symbol expressions for resource usage propagation across the call graph, plus module-wide maxima symbols for VGPR/AGPR/SGPR/named-barrier accounting.
- Key symbols/deps/integration: `gatherResourceInfo`, `assignResourceInfoExpr`, `flattenedCycleMax`, `finalize`, `createTotalNumVGPRs`, `createTotalNumSGPRs`; depends on `AMDGPUResourceUsageAnalysis`, `AMDGPUMCExpr` variants (`max`, `or`, extra SGPRs, total VGPRs), target symbol naming, and object-linking mode in `AMDGPUTargetMachine`.
- Risks/study notes: recursion handling is intentionally heuristic and only robust for expected expression shapes, indirect calls force worst-case module maxima for some resources, and object-linking mode disables transitive propagation entirely in favor of concrete local symbols.
