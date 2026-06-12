# Research: sources/linux/arch/arm/vfp/vfpsingle.c

## Purpose
This file implements software emulation for ARM VFP single-precision data-processing instructions. It mirrors the double-precision emulator but targets 32-bit IEEE-754 operands, comparisons, arithmetic, square root, and integer conversions.

## Important APIs/data structures
- Core helpers:
  - `vfp_single_normalise_denormal()`
  - `vfp_single_normaliseround()` / `__vfp_single_normaliseround()`
  - `vfp_propagate_nan()`
  - `vfp_estimate_sqrt_significand()`
- Arithmetic and conversion handlers:
  - `vfp_single_fsqrt()`, `vfp_single_fadd()`, `vfp_single_fsub()`, `vfp_single_fmul()`, `vfp_single_fdiv()`
  - multiply-accumulate family `vfp_single_fmac()`, `vfp_single_fnmac()`, `vfp_single_fmsc()`, `vfp_single_fnmsc()`, `vfp_single_fnmul()`
  - comparisons `vfp_single_fcmp()`, `vfp_single_fcmpe()`, `vfp_single_fcmpz()`, `vfp_single_fcmpez()`
  - conversions `vfp_single_fcvtd()`, `vfp_single_fuito()`, `vfp_single_fsito()`, `vfp_single_ftoui()`, `vfp_single_ftouiz()`, `vfp_single_ftosi()`, `vfp_single_ftosiz()`
- Dispatch tables:
  - `fops_ext[32]`
  - `fops[16]`
- Entry point:
  - `u32 vfp_single_cpdo(u32 inst, u32 fpscr)`
- Data structures:
  - `struct vfp_single`
  - default quiet NaN `vfp_single_default_qnan`

## Control flow
- `vfp_single_cpdo()` decodes trapped single-precision CPDO instructions and dispatches via the opcode tables.
- Handlers unpack source registers, classify special values, execute the requested operation, and normalize/round the result into the architectural destination register with `vfp_put_float()`.
- `vfp_single_normaliseround()` centralizes exponent adjustment, underflow/overflow handling, rounding-mode logic, and exception-bit generation in FPSCR terms.
- `vfp_estimate_sqrt_significand()` provides the approximation used by `vfp_single_fsqrt()`.
- Compare operations write condition flags into the returned exception/status bitmask rather than producing a data result.

## Dependencies
- Shared arithmetic/data-model helpers from `vfp.h`.
- Instruction decoding and FPSCR helpers from `vfpinstr.h`.
- Register access helpers in `vfphw.S`.
- `do_div` from `<asm/div64.h>` for sqrt and division support.

## Integration points
- Reached from `vfp_emulate_instruction()` in `vfpmodule.c` for single-precision bounced instructions.
- Shares exception semantics and helper conventions with `vfpdouble.c`.

## Risks
- Single-precision edge cases are subtle in the same way as double-precision ones, especially NaN signaling, conversion saturation, and round-to-nearest tie handling.
- The code is table-driven and optimized for compactness, which raises review difficulty for opcode coverage.

## Test/build signals
- Builds as `vfpsingle.o`.
- Runtime confidence requires arithmetic, compare, sqrt, denormal, and conversion coverage across all rounding modes and exception masks.
- Regressions would show as wrong FP results or incorrect `SIGFPE`/FPSCR behavior.
