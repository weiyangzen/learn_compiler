# Research: sources/llvm-project/compiler-rt/lib/builtins/aarch64/fp_mode.c

## Purpose
Implements AArch64 floating-point environment helpers used by soft-float runtime routines to query rounding mode and raise the inexact exception flag.

## Important APIs/Data Structures
Exports `CRT_FE_ROUND_MODE __fe_getround(void)` and `int __fe_raise_inexact(void)`. Defines FPCR rounding encodings, FPSR inexact bit `0x10`, and a weak soft-float fallback variable `__aarch64_fe_default_rmode`.

## Control Flow
With `__ARM_FP`, `__fe_getround` reads `fpcr`, extracts bits 23:22, and maps AArch64 encodings to compiler-rt rounding enums; `__fe_raise_inexact` reads `fpsr` and writes it back with the inexact bit set. Without hardware FP, getround returns the weak default and raise-inexact is a no-op.

## Dependencies
Depends on `../fp_mode.h`, `<stdint.h>`, and AArch64 system-register inline assembly when `__ARM_FP` is defined.

## Integration Points
Used by floating-point builtins that need target rounding mode or need to report inexact. The weak fallback lets soft-float environments override rounding behavior at link time.

## Risks
Risks are incorrect FPCR bit mapping, system-register access on targets where it is not legal, and no-op soft-float exception behavior hiding tests that expect hardware flags.

## Test/Build Signals
Build signals are `__ARM_FP` and successful assembly of `mrs/msr fpcr/fpsr`. Tests should verify all four rounding modes and inexact flag mutation on hardware-FP AArch64, plus weak-symbol override behavior for soft-float.
