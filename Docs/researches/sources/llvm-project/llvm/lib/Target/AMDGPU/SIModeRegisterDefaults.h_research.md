# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIModeRegisterDefaults.h

Source group: `group-006461-059549c4fb5c`
Grouped report: `Docs/researches/groups/group-006461-059549c4fb5c_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIModeRegisterDefaults.h`
- Purpose: defines `SIModeRegisterDefaults`, a small value object for default `MODE` register state on AMDGPU, plus AMDGPU-specific floating-rounding encodings used by `llvm.get.rounding`.
- Important symbols: `IEEE`, `DX10Clamp`, `FP32Denormals`, `FP64FP16Denormals`; `getDefaultForCallingConv()` flips `IEEE` off for shader calling conventions; `fpDenormModeSPValue()` / `fpDenormModeDPValue()` translate `DenormalMode` into `FP_DENORM_*` hardware fields.
- Dependencies: `Utils/AMDGPUBaseInfo.h` for `CallingConv`, shader checks, and denorm encodings; `llvm/ADT/FloatingPointMode.h` for `DenormalMode` and `RoundingMode`; forward-declared `GCNSubtarget`.
- Integration role: shared policy layer between IR/function attributes, calling convention defaults, and final mode-register encoding. `isInlineCompatible()` exposes the subset of mode state considered safe for inlining decisions.
- Risks/study notes: denormal helpers encode only preserve-sign vs flush combinations visible here; full construction from `Function`/`GCNSubtarget` is external. `AMDGPUFltRounds` mixes standard `RoundingMode` values with AMDGPU-only extended cases starting at `8`, so consumers must not assume ISO `FLT_ROUNDS` numbering only.
