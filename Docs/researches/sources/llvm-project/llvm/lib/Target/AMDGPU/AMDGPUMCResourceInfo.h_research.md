# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMCResourceInfo.h

Source group: `group-006438-ba897a616267`
Grouped report: `Docs/researches/groups/group-006438-ba897a616267_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMCResourceInfo.h`
- Purpose: declares the MC resource propagation API and resource-kind taxonomy.
- Key symbols/deps/integration: enum `ResourceInfoKind`, max-candidate accumulators, symbol getters, `gatherResourceInfo`, `finalize`, and helpers for total SGPR/VGPR expressions; depends on `AMDGPUResourceUsageAnalysis` and `AMDGPUMCExpr`.
- Risks/study notes: comments capture an important contract difference between normal compilation and link-time object linking; implementation complexity is concentrated in recursion/resource propagation semantics, not in this header.
