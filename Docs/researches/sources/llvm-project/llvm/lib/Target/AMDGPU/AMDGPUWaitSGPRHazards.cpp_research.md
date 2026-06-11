# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUWaitSGPRHazards.cpp

Source group: `group-006444-8937f18c1b81`
Grouped report: `Docs/researches/groups/group-006444-8937f18c1b81_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUWaitSGPRHazards.cpp`
- **Purpose:** Machine-function pass for GFX12 SGPR-read hazard mitigation via inserted `S_WAITCNT_DEPCTR` and optional `DS_NOP` culls.
- **Important symbols/configuration:** `AMDGPUWaitSGPRHazards` internal engine, `HazardState`, `BlockHazardState`, `runOnMachineBasicBlock`, `mergeConsecutiveWaitAlus`, and `updateGetPCBundle`. Hidden options control enablement and culling behavior at function boundaries or memory waits. Hazard tracking distinguishes SALU-written SGPRs, VALU-written SGPRs, VCC source, tracked SGPR banks, and active flat instructions.
- **Dependencies:** Depends on `GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, depctr encoding/decoding helpers from `AMDGPU::DepCtr`, and machine CFG iteration/fixed-point propagation.
- **Integration role:** Runs late in machine codegen (`addPreEmitPass`) after post-RA scheduling/hazard handling, inserting explicit waits that hardware requires for VALU reads of recently written SGPRs.
- **Risks:** This is correctness-sensitive hardware hazard logic. The analysis is a forward dataflow fixed point over merged predecessor states; mistakes in merge monotonicity or tracked-register classification could under-insert waits. Cull heuristics intentionally trade correctness-neutral state reset for performance/compile-time policy and are sensitive to call boundaries, FLAT ops, and bundles like `S_GETPC_B64`.
- **Study notes:** The key model is “tracked SGPR pair banks read by VALU”; only those participate in future hazards. Existing wait instructions and memory ops clear subsets of hazard state. The pass performs a non-emitting analysis phase, then a second emission phase that assumes state convergence.
