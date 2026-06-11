# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIModeRegisterDefaults.cpp

Source group: `group-006460-2d43fd62cb00`
Grouped report: `Docs/researches/groups/group-006460-2d43fd62cb00_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIModeRegisterDefaults.cpp`
- Purpose: computes default `SIModeRegisterDefaults` from function attributes/subtarget features and provides constexpr translation tables between LLVM/AMDGPU `FLT_ROUNDS` enums and AMDGPU MODE-register hardware encodings.
- Important symbols/configuration:
  - `SIModeRegisterDefaults::SIModeRegisterDefaults(const Function&, const GCNSubtarget&)`:
    - starts from calling-convention defaults,
    - optionally overrides `IEEE` and `DX10Clamp` from function attributes,
    - imports denormal modes from `Function::getDenormalFPEnv()`.
  - `AMDGPU::FltRoundConversionTable`: hardware MODE bits → `AMDGPUFltRounds`.
  - `AMDGPU::FltRoundToHWConversionTable`: `AMDGPUFltRounds` → packed hardware mode bits.
  - Helper constexpr encoders/decoders (`getModeRegisterRoundMode`, `encodeFltRoundsTable*`, `decodeFltRoundToHWConversionTable`).
- Dependencies:
  - Depends only on `SIModeRegisterDefaults.h` and `GCNSubtarget.h`, but semantically ties into AMDGPU rounding-mode constants/macros such as `FP_ROUND_ROUND_TO_*`, `F32FltRoundOffset`, and `F64FltRoundOffset`.
- Integration role:
  - Supplies the default mode-state object used elsewhere, including MIR-serializable `yaml::SIMode` construction in `SIMachineFunctionInfo.h`.
  - The constexpr conversion tables allow backend code to translate between IR-visible rounding concepts and packed MODE register fields without runtime branching.
- Risks / sharp edges:
  - Conversion tables depend on careful packed-bit layout and “extended” FLT_ROUNDS index adjustment via `ExtendedFltRoundOffset`; off-by-one errors would silently corrupt codegen.
  - Correctness is guarded with many `static_assert`s, which is a strong signal that this file is intended to be purely compile-time verified logic.
- Study notes:
  - This file is mostly lookup-table engineering. The important takeaway is that AMDGPU supports mixed f32/f64 rounding encodings, and LLVM models them with both standard and extended `AMDGPUFltRounds` values.
