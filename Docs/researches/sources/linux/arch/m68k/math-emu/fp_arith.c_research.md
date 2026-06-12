# Research: sources/linux/arch/m68k/math-emu/fp_arith.c

## Purpose
This file contains the core C arithmetic kernels for the m68k floating-point emulator, implementing the semantic heart of add/subtract/compare/test, multiply/divide, single-precision-specialized multiply/divide, integer rounding operations, remainder/modulus, and exponent scaling.

## Important APIs/Data Structures
Important exported objects are the canonical NaN and infinity constants `fp_QNaN` and `fp_Inf`, plus the arithmetic entry points declared in `fp_arith.h`: `fp_fabs`, `fp_fneg`, `fp_fadd`, `fp_fsub`, `fp_fcmp`, `fp_ftst`, `fp_fmul`, `fp_fdiv`, `fp_fsglmul`, `fp_fsgldiv`, `fp_fmod`, `fp_frem`, `fp_fint`, `fp_fintrz`, and `fp_fscale`. The main data structure is `struct fp_ext`, with `mant`, `lowmant`, `exp`, and `sign` fields accessed through helpers in `fp_emu.h` and `multi_arith.h`.

## Control Flow
Most entry points begin with `fp_monadic_check` or `fp_dyadic_check`, which normalize operands and short-circuit NaN propagation. Arithmetic then branches heavily on special cases: infinities, zeros, denormals, rounding mode, and exponent overflow/underflow. `fp_fadd()` aligns exponents and either adds or subtracts mantissae; `fp_fmul()` and `fp_fdiv()` normalize operands, use 128-bit mantissa helpers, and then renormalize the result; the single-precision variants use cheaper 32-bit mantissa paths. `fp_roundint()` truncates according to exponent range and then applies IEEE-style rounding mode logic. `modrem_kernel()` composes division, rounding, multiply, and subtract to implement `fmod` and `frem`. `fp_fscale()` converts the second operand to an integer using round-to-zero semantics before adjusting the destination exponent.

## Dependencies
Dependencies are `fp_emu.h` for macros, FPSR updates, and normalization hooks; `multi_arith.h` for multi-precision mantissa operations; and `fp_arith.h` for declarations. The file also assumes `FPDATA` provides temporary registers, rounding mode, and FPSR storage through the architecture emulation state.

## Integration Points
`fp_scan.S` dispatches decoded FPU opcodes directly to these functions. `fp_log.c` reuses `fp_fadd()`, `fp_fdiv()`, and `fp_fmul()` inside `fp_fsqrt()`. Final rounding and exception-to-status conversion are handled later by `fp_util.S`, so these kernels primarily set raw exception bits and shape `struct fp_ext` results.

## Risks
This file encodes IEEE-like behavior in a compact, manually optimized style, so special-case mistakes can silently corrupt emulation. Several operations modify source operands in place during normalization or sign inversion, which is safe only because callers understand those conventions. Overflow/underflow and quotient-byte handling depend on the exact layout of `FPDATA->fpsr` and `struct fp_ext`. The single-precision-specialized paths trade precision for speed by truncating mantissa bits early.

## Test/Build Signals
Build signal: successful compilation against asm-backed normalization/conversion helpers and resolution of all exported arithmetic symbols. Runtime signals include correct emulation of arithmetic-heavy FPU instructions, proper NaN/Inf propagation, and expected FPSR exception accumulation after finalization in `fp_util.S`.
