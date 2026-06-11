# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegBankCombiner.cpp

Source group: `group-006440-3b9dd55ae405`
Grouped report: `Docs/researches/groups/group-006440-3b9dd55ae405_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegBankCombiner.cpp`
- Purpose: post-regbankselect GlobalISel combiner for AMDGPU generic machine instructions. It performs bank-aware combines once register banks are known, with generated matcher support from `AMDGPUGenRegBankGICombiner.inc`.
- Main implementation: `AMDGPURegBankCombinerImpl` derives from `Combiner`, owns subtarget/register-bank/TRI/TII references plus `CombinerHelper`, and overrides `tryCombineAll`. The pass wrapper configures one-pass combining, no full DCE, and optional dominator-tree use outside `-O0`.
- Important custom combines:
  - min/max chains to `G_AMDGPU_{S,U,F}MED3` via `matchMed`, `matchIntMinMaxToMed3`, `matchFPMinMaxToMed3`
  - floating clamp folding via `matchFPMinMaxToClamp`, `matchFPMed3ToClamp`, `applyClamp`
  - zexted shift-amount canonicalization in `applyCanonicalizeZextShiftAmt`
  - D16 packed load formation in `combineD16Load` / `applyD16Load`
- Bank-sensitive helpers: `isVgprRegBank` and `getAsVgpr` ensure med3 operands are in VGPRs, reusing or inserting `COPY`s as needed. Some combines require VGPR destinations or specific scalar widths/subtarget features such as `hasMed3_16()`.
- Semantic constraints: floating combines explicitly reason about IEEE mode, DX10 clamp mode, NaN/SNaN behavior, inline-constant profitability, and known-not-NaN facts from `GISelValueTracking`. This is not just algebraic folding; it is ISA-mode-aware.
- Integration role: this sits after register bank assignment and before final instruction selection, cleaning up generic MIR into AMDGPU-specific generic ops that select better.
- Risks/limits: correctness depends on fast-math/value-tracking predicates and mode bits from `SIMachineFunctionInfo`; some combines are purposely blocked for unsupported vector widths/types or non-inlineable single-use constants; fixed-point iteration is disabled, so opportunities created by one combine may not cascade further in this pass.
- Study notes: focus on the custom non-generated methods; the generated combiner handles rule plumbing, while the handwritten logic explains AMDGPU-specific profitability and semantic guards.
