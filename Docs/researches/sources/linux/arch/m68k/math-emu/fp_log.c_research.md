# Research: sources/linux/arch/m68k/math-emu/fp_log.c

## Purpose
This file holds the logarithmic/exponential-class math entry points for the m68k floating-point emulator. In practice, only square root, `fgetexp`, and `fgetman` have substantive implementations here; the other transcendental operations are stubs.

## Important APIs/Data Structures
Exported APIs are `fp_fsqrt`, `fp_fetoxm1`, `fp_fetox`, `fp_ftwotox`, `fp_ftentox`, `fp_flogn`, `fp_flognp1`, `fp_flog10`, `fp_flog2`, `fp_fgetexp`, and `fp_fgetman`. The file also defines a local normalized constant `fp_one` used by the square-root seed formula.

## Control Flow
`fp_fsqrt()` starts with `fp_monadic_check`, rejects negative inputs with NaN, passes through zero and infinity, normalizes exponent parity by folding one exponent bit into the mantissa, seeds the approximation with `(1 + x) / 2`, and then runs nine Newton iterations using `fp_fdiv()` and `fp_fadd()`. `fp_fgetexp()` converts the biased exponent to an integer-valued extended result, while `fp_fgetman()` returns the input with exponent forced to 1.0 range. All exponential and logarithmic functions other than square root are stubs that normalize/copy the source and return it unchanged after a debug print.

## Dependencies
Dependencies are `fp_arith.h` for reused arithmetic kernels, `fp_emu.h` for operand checks and conversions, and the emulated floating-point state accessed through those helpers.

## Integration Points
`fp_scan.S` dispatches a large set of opcodes to the functions in this file. `fp_fsqrt()` depends directly on the arithmetic kernels from `fp_arith.c`, and final rounding/exception handling still occurs later in `fp_util.S`.

## Risks
Most of the transcendental instruction set is not implemented beyond a placeholder no-op-like behavior, which is a major semantic gap if these opcodes are exercised. Even the square-root path relies on iterative convergence and the correctness of reused arithmetic primitives. Because stubs return normalized input rather than trapping, unsupported operations may fail silently from a user-space perspective.

## Test/Build Signals
Build signal: successful compilation and link resolution against arithmetic helpers. Runtime signals would include correct `fsqrt`, `fgetexp`, and `fgetman` behavior, and visible limitations or incorrect results if software uses the currently stubbed logarithm/exponential opcodes.
