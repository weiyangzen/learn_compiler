# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/MCA/AMDGPUCustomBehaviour.cpp

Source group: `group-006451-1610ab9d349b`
Grouped report: `Docs/researches/groups/group-006451-1610ab9d349b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCA/AMDGPUCustomBehaviour.cpp`
- Purpose: adds AMDGPU-specific llvm-mca behavior for waitcnt semantics and instruction post-processing, especially because raw `MCInst -> mca::Instruction` lowering loses operand detail needed for `s_waitcnt`.
- Important symbols/config:
  - `AMDGPUInstrPostProcess::postProcessInstruction()` re-attaches waitcnt operands by copying MC operands into MCA operands.
  - `AMDGPUCustomBehaviour::checkCustomHazard()` routes waitcnt opcodes to `handleWaitCnt()`.
  - `handleWaitCnt()` scans in-flight instructions, counts outstanding VM/EXP/LGKM/VS events, and returns a stall cycle estimate.
  - `computeWaitCnt()` decodes per-ISA wait counters from specific waitcnt forms.
  - `generateWaitCntInfo()` precomputes which counters each source instruction may affect, using MC descriptor flags.
  - `LLVMInitializeAMDGPUTargetMCA()` registers custom behavior and post-processing for both R600 and GCN.
- Dependencies: llvm-mca `CustomBehaviour`, `Instruction`, `InstRef`, target registry hooks, AMDGPU instruction flags, `decodeWaitcnt`, target parser/ISA version helpers.
- Integration role: makes llvm-mca simulations more realistic for AMDGPU by modeling hazards not represented cleanly in schedule tables.
- Risks:
  - The implementation is intentionally conservative for FLAT/memory classification because MC-layer information is incomplete; this can over-stall analyses.
  - `s_waitcnt_depctr` is explicitly unmodeled.
  - Accuracy depends on `InstrWaitCntInfo` matching backend waitcnt semantics from other passes like `SIInsertWaitcnts`.
- Study notes: compare `generateWaitCntInfo()` comments with `SIInsertWaitcnts::updateEventWaitcntAfter()` when studying fidelity gaps.
