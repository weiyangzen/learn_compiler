# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/fp_mode.c

## Purpose
Implements ARM-specific floating-point mode utilities for compiler-rt: reading the current rounding mode and raising the inexact exception flag.

## Important APIs/Data Structures
Exports `__fe_raise_inexact`. It also defines `__fe_getround` and, on soft-float targets, a weak `__arm_fe_default_rmode` initialized to `CRT_FE_TONEAREST`.

## Control Flow
On hard-float targets, `__fe_getround` reads FPSCR with `vmrs`, extracts the rounding-mode field, and maps it to compiler-rt `CRT_FE_*` values. On soft-float targets it returns the weak default variable. `__fe_raise_inexact` reads FPSCR, ORs in `ARM_INEXACT`, writes it back with `vmsr`, and is a no-op success return on soft-float targets.

## Dependencies
Includes `../fp_mode.h`, `stdint.h`. It depends on the generic `fp_mode.h` contract and ARM target definitions.

## Integration Points
Floating-point builtins can use this as their ARM backend for runtime mode-sensitive behavior rather than embedding mode reads in each arithmetic helper.

## Risks
Risks are stale assumptions about FPSCR field layout, soft-float users overriding `__arm_fe_default_rmode` with an incompatible value, and hard-float builds where inline VFP system-register access is unavailable.

## Test/Build Signals
Build signals are successful C compilation with and without `__ARM_FP`. Runtime tests should change hardware rounding modes where supported, verify `__fe_getround`, and confirm `__fe_raise_inexact` sets the FPSCR inexact bit on hard-float targets.

## Source Notes
This report is based on the listed file only. The file has 61 source lines. Exported or macro-level symbols detected here: `__fe_raise_inexact`. Includes detected here: `../fp_mode.h`, `stdint.h`.
