# Research: sources/gcc/libphobos/libdruntime/config/loongarch/switchcontext.S

## Purpose
This file implements LoongArch fiber context switching for both 32-bit and 64-bit GPR models, with optional floating-point state preservation.

## Important APIs/data structures
- Exported symbol: `fiber_switchContext`.
- Preprocessor-selected load/store macros: `GPR_L`, `GPR_S`, `FPR_L`, `FPR_S`, `ADDSP`, plus size constants `SZ_GPR` and `SZ_FPR`.
- Saved registers include GPRs `r21`, `fp`, `s0-s8`, return register `r1`, and optionally FPRs `f24-f31`.

## Control flow
- Allocates space for saved GPRs, stores return address and optional FPRs below the exposed stack area to avoid GC scanning, then writes callee-saved GPRs.
- Stores current `sp` through `$a0`, switches `sp` to `$a1`, restores the new stack’s return address, floating-point state, and GPRs, then deallocates the GPR frame and jumps through `$r1`.

## Dependencies
- Includes `../common/threadasm.S`.
- Requires LoongArch ABI macros such as `__loongarch_lp64`, `__loongarch64_ilp32`, `__loongarch_double_float`, or `__loongarch_single_float`.

## Integration points
- Selected by `DRUNTIME_CPU_LOONGARCH`.
- Supplies the assembly backend for druntime fiber switching instead of relying on `swapcontext`.

## Risks
- The file intentionally hides return and FP save slots from the GC; stack layout changes elsewhere must preserve that contract.
- Unsupported GPR sizes are hard-failed at preprocess time, so new ABI variants need explicit maintenance.
- Mixed float ABI environments can change which registers are actually live.

## Test/build signals
- Build-time signal is the compile-time ABI selection and `#error` for unknown models.
- No fallback path is present in-file; successful assembly is the main signal that LoongArch fiber support is configured correctly.
