# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULowerModuleLDSPass.cpp

Source group: `group-006438-ba897a616267`
Grouped report: `Docs/researches/groups/group-006438-ba897a616267_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULowerModuleLDSPass.cpp`
- Purpose: major LDS lowering pass that removes non-kernel-function dependence on raw LDS globals by re-partitioning LDS accesses into module/table/kernel/hybrid strategies, creating replacement structs/tables, assigning per-kernel IDs, and recording absolute LDS addresses for backend layout enforcement.
- Key symbols/deps/integration: central class `AMDGPULowerModuleLDS`; major helpers include `partitionVariablesIntoIndirectStrategies`, `lowerModuleScopeStructVariables`, `lowerKernelScopeStructVariables`, `buildLookupTable`, `lowerDynamicLDSVariables`, `runOnModuleNormal`, `runOnModuleLinkTime`, `createLDSVariableReplacement`, and `refineUsesAlignmentAndAA`. It depends heavily on `AMDGPUMemoryUtils`, `CallGraph`, `OptimizedStructLayout`, alias metadata, `amdgcn_lds_kernel_id`, backend consumption of `MD_absolute_symbol`, and function metadata like `"llvm.amdgcn.lds.kernel.id"` / `"amdgpu-lds-size"`.
- Risks/study notes: this file is full of explicit limitations and backend contracts: name-based kernel-to-struct mapping is fragile, repeated-pass/debug renaming can break invariants, link-time mode changes semantics substantially, hybrid heuristics are deterministic but nontrivial, and correctness relies on later passes preserving metadata and not introducing conflicting LDS objects.
