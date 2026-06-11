# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUInsertDelayAlu.cpp

Source group: `group-006435-12be25d07fe5`
Grouped report: `Docs/researches/groups/group-006435-12be25d07fe5_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUInsertDelayAlu.cpp`
- Purpose: machine pass that inserts `s_delay_alu` on GFX11+ to avoid scoreboard stalls between VALU/TRANS/SALU producers and dependent consumers.
- Important symbols:
  - `AMDGPUInsertDelayAlu::instructionWaitsForVALU` / `instructionWaitsForSGPRWrites` classify instructions with implicit hardware waits.
  - `DelayType` splits producers into `VALU`, `TRANS`, `SALU`, `OTHER`.
  - `DelayInfo` tracks remaining cycles plus relative recency counters for encodable delay classes; `merge` forms worst-case path unions at CFG joins.
  - `DelayState` maps `MCRegUnit -> DelayInfo`; `advance` ages all pending hazards as issue cycles elapse.
  - `emitDelayAlu` encodes immediate fields, opportunistically folds a new single delay into the prior emitted `s_delay_alu` using skip counts.
- Dependencies/configuration:
  - Uses `GCNSubtarget`, `SIInstrInfo`, `TargetRegisterInfo`, `TargetSchedModel`, and `SIMachineFunctionInfo`.
  - Disabled unless `ST->hasDelayAlu()` and occupancy is greater than 1 wave/EU.
  - Latency comes from `SchedModel->computeOperandLatency`; issue cost from `SIInstrInfo::getNumWaitStates`.
- Integration role: post-isel / machine-level hazard mitigation. It first solves a forward dataflow fixed point over basic blocks (`BlockState`), then does a final emission pass once entry states stabilize.
- Risks:
  - Conservative behavior: `instructionWaitsForVALU` clears all outstanding delays, even SALU, per TODO.
  - Only scans explicit uses/defs; implicit operand hazards are called out as TODOs.
  - `LastSGPRFromVALU` uses regunit `0` as a sentinel even though comment notes `0` is valid.
  - Skip-region folding is disabled around `S_SET_VGPR_MSB` because hardware counting is unclear.
- Study notes:
  - TRANS is treated separately from generic VALU because `s_delay_alu` has different encoding lanes and interaction rules.
  - CFG convergence is handled by merging delay states from predecessors, not by recomputing per-instruction path histories.
  - Bundles are inspected as top-level members only; no insertion occurs inside bundles.
