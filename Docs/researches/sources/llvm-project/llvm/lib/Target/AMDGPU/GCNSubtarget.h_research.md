# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/GCNSubtarget.h

Source group: `group-006451-1610ab9d349b`
Grouped report: `Docs/researches/groups/group-006451-1610ab9d349b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNSubtarget.h`
- Purpose: declares the AMDGPU GCN-specific subtarget interface: feature queries, hazard predicates, resource limits, scheduler hooks, and ABI-facing SGPR accounting helpers.
- Important symbols/config:
  - Core state: `TargetID`, `Gen`, `InstrItins`, `LDSBankCount`, `InstCacheLineSize`, `DynamicVGPR`, `MaxHardClauseLength`, and generated feature booleans from `AMDGPUGenSubtargetInfo.inc`.
  - Backend service objects: `SIInstrInfo`, `SITargetLowering`, `SIFrameLowering`, GlobalISel members, `SelectionDAGTargetInfo`.
  - Large family of feature predicates (`hasFlatScratchEnabled`, `hasExtendedWaitCounts`, `hasVOPD3`, `supportsWave32`, `supportsWave64`, hazard checks, instruction availability queries).
  - Resource APIs: SGPR/VGPR/AGPR totals, alloc granules, max/min counts, occupancy, workgroup/waves-per-EU helpers.
  - `GCNUserSGPRUsageInfo` models per-function user SGPR ABI payloads and field widths.
- Dependencies: generated subtarget info, `AMDGPUSubtarget`, `SI*` lowering/instr/frame classes, `AMDGPU::IsaInfo`, HSA kernel descriptor constants, LLVM machine scheduler interfaces.
- Integration role: the rest of the AMDGPU backend uses this header as the capability contract for codegen legality, instruction availability, hazard insertion, register allocation budgets, and ABI lowering.
- Risks:
  - The header exposes a very broad boolean surface; subtle semantic overlap between flags can make feature reasoning brittle.
  - Many helpers encode hardware errata and generation cutoffs inline, so correctness depends on keeping them synchronized with ISA evolution.
- Study notes: group methods by concern rather than reading top-to-bottom: capability predicates, hazard predicates, occupancy/register math, then ABI/user-SGPR helpers.
