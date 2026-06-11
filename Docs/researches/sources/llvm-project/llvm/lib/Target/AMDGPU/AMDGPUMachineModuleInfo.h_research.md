# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMachineModuleInfo.h

Source group: `group-006438-ba897a616267`
Grouped report: `Docs/researches/groups/group-006438-ba897a616267_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMachineModuleInfo.h`
- Purpose: stores AMDGPU synchronization-scope IDs and exposes inclusion logic for the AMDGPU memory model.
- Key symbols/deps/integration: getters for cross-address-space and single-address-space scopes, `getSyncScopeInclusionOrdering`, `isOneAddressSpace`, and `isSyncScopeInclusion`; depends on LLVM sync-scope IDs and AMDGPU’s inclusive-scope semantics.
- Risks/study notes: inclusion rules are target-specific and asymmetric for one-address-space scopes; unsupported scopes return `std::nullopt`, so callers must handle tri-state results.
