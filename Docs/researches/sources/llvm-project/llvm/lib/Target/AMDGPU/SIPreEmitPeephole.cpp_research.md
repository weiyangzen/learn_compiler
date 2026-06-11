# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIPreEmitPeephole.cpp

Source group: `group-006461-059549c4fb5c`
Grouped report: `Docs/researches/groups/group-006461-059549c4fb5c_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIPreEmitPeephole.cpp`
- Purpose: pre-emit cleanup/peephole pass for branches, GPR-index mode setup, and GFX940 MFMA-adjacent packed-op unpacking.
- Important symbols:
  - Branch simplification: `optimizeVccBranch()`, `removeExeczBranch()`, `mustRetainExeczBranch()`, `BranchWeightCostModel`.
  - Loop bookkeeping: `updateMLIBeforeRemovingEdge()` patches `MachineLoopInfo` when deleting backedges.
  - Index-mode cleanup: `optimizeSetGPR()` removes redundant `S_SET_GPR_IDX_ON/OFF` sequences.
  - MFMA overlap tuning: `collectUnpackingCandidates()`, `canUnpackingClobberRegister()`, `performF32Unpacking()`, `createUnpackedMI()`, `addOperandAndMods()`.
- Dependencies: `GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, `MachineLoopInfo`, schedule model APIs, branch probabilities, and AMDGPU packed/MFMA opcode metadata.
- Integration role: final target-specific polish before emission, including profitability-driven removal of `s_cbranch_execz` and transforming `V_PK_*_F32` into two scalar-lane `V_*_F32_e64` ops when co-issue with MFMA is expected to help.
- Risks/study notes: branch removal is guarded by both legality and a simple latency model; loop-info repair is only implemented for specific backedge removal. Unpacking is intentionally conservative about register clobbering, side effects with empty EXEC, and instruction windows bounded by MFMA release cycles.
