# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/GCNSubtarget.cpp

Source group: `group-006451-1610ab9d349b`
Grouped report: `Docs/researches/groups/group-006451-1610ab9d349b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNSubtarget.cpp`
- Purpose: implements `GCNSubtarget` runtime setup and policy decisions for AMD GCN/rdna-like targets: feature normalization, scheduler policy, occupancy/register budgeting, wave-size validation, and user-SGPR usage calculation.
- Important symbols/config:
  - CLI flags: `EnableVGPRIndexMode`, `UseAA`, `NSAThreshold`.
  - `initializeSubtargetDependencies()` builds `FullFS`, injects default features for HSA, resolves mutually exclusive wavefront-size bits, fills fallback hardware defaults (`MaxPrivateElementSize`, `LDSBankCount`, `FlatOffsetBitWidth`, `InstCacheLineSize`), and initializes `TargetID`.
  - `checkSubtargetFeatures()` diagnoses invalid `wavefrontsize32/64` combinations and illegal xnack settings.
  - Resource/occupancy helpers: `computeOccupancy`, `getBaseMaxNumSGPRs`, `getBaseMaxNumVGPRs`, `getMaxNumVectorRegs`, `getBaseReservedNumSGPRs`.
  - Scheduler-sensitive helpers: `getRealSchedDependency`, `adjustSchedDependency`, `overrideSchedPolicy`, `overridePostRASchedPolicy`, `mirFileLoaded`.
- Dependencies: heavily relies on `AMDGPU::IsaInfo`, `SIInstrInfo`, `SIRegisterInfo`, `SIMachineFunctionInfo`, generated subtarget feature data from `AMDGPUGenSubtargetInfo.inc`, and function attributes like `amdgpu-num-sgpr`, `amdgpu-num-vgpr`, `amdgpu-agpr-alloc`, `amdgpu-post-ra-direction`.
- Integration role: this is the central backend policy object used by instruction selection, legalizer, register bank info, SelectionDAG, scheduling, MIR parsing, and function-level ABI/resource planning.
- Risks:
  - Many defaults are implicit and generation-dependent; changing feature strings or wave defaults can silently alter ABI/resource behavior.
  - Scheduling dependency refinement handles only specific subregister/VOP3P cases; gaps can mis-model hazards or lose latency precision.
  - Attribute parsing often falls back silently on invalid values, so bad metadata may degrade to default behavior instead of hard-failing.
- Study notes: trace `initializeSubtargetDependencies()` first, then the SGPR/VGPR limit pipeline (`getReservedNumSGPRs` -> `getBaseMaxNumSGPRs` / `getBaseMaxNumVGPRs` -> `computeOccupancy`), then scheduling hooks.
