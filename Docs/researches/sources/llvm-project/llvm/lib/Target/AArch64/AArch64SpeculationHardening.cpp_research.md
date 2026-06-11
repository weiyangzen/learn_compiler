# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SpeculationHardening.cpp

Source group: `group-006419-4ac220bb51f1`
Grouped report: `Docs/researches/groups/group-006419-4ac220bb51f1_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SpeculationHardening.cpp`
- Purpose: implements a post-register-allocation `MachineFunctionPass` that hardens AArch64 code against control-flow misspeculation and optionally hardens loads against transient-execution leakage.
- Important symbols/config:
  - Hidden flag `HardenLoads` (`aarch64-slh-loads`, default `true`) controls automatic load hardening.
  - Pass class `AArch64SpeculationHardening` reserves `X16/W16` as the taint register when possible.
  - Core state:
    - `UseControlFlowSpeculationBarrier`: fallback mode when X16/W16 is already used; inserts `DSB SYS` + `ISB` instead of taint tracking.
    - `RegsNeedingCSDBBeforeUse` and `RegsAlreadyMasked`: bitvectors tracking masking/barrier state.
  - Control-flow instrumentation:
    - `endsWithCondControlFlow` analyzes flag-based conditional branches.
    - `instrumentControlFlow` splits critical edges and inserts `CSEL` taint propagation on true/false paths, or full barriers.
    - Call/return boundaries propagate taint through `SP` using `insertRegToSPTaintPropagation` and `insertSPToRegTaintPropagation`.
  - Load hardening:
    - `slhLoads` scans `mayLoad()` instructions.
    - GPR loads harden loaded values via `SpeculationSafeValueX/W`; non-GPR loads harden address registers instead.
    - `lowerSpeculationSafeValuePseudos` expands pseudos into `AND` with the taint register and inserts `CSDB` as late as possible before use.
- Dependencies/integration:
  - Depends on `AArch64Subtarget`, `AArch64BaseInfo`, `TargetInstrInfo`, `TargetRegisterInfo`, `RegScavenger`, branch analysis, and AArch64 pseudo/real opcodes.
  - Runs only when the IR function has `Attribute::SpeculativeLoadHardening`.
  - Assumes instruction selection avoided CBZ/CBNZ/TBZ/TBNZ-style branches for hardened code; comments say selectors must enforce that.
- Risks:
  - The scheme is register- and control-flow-sensitive; if `X16/W16` is used, the pass falls back to heavier barriers.
  - Load hardening is conservative and may over-harden, especially around non-GPR loads and address computation.
  - Correctness relies on late MIR properties: branch analysis, available scavenged temp registers, and alias tracking.
  - Several `FIXME`s highlight missing optimizations and potential future gather/SVE complications.
- Study notes:
  - The pass has three phases in `runOnMachineFunction`: load hardening pseudo insertion, entry taint initialization, then per-block control-flow instrumentation plus pseudo expansion.
  - The design intentionally uses `CSEL` + `CSDB` rather than only full barriers, trading complexity for lower steady-state cost.
