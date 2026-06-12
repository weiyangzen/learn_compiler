# Research: sources/linux/arch/arm/vfp/vfpdouble.c

## Purpose
This file implements software emulation for ARM VFP double-precision data-processing instructions. It decodes IEEE-754 double operations, performs arithmetic and conversions in software, updates FPSCR exception state, and writes results back to VFP registers.

## Important APIs/data structures
- Core helpers:
  - `vfp_double_normalise_denormal()`
  - `vfp_double_normaliseround()`
  - `vfp_propagate_nan()`
- Arithmetic and conversion handlers:
  - `vfp_double_fsqrt()`, `vfp_double_fadd()`, `vfp_double_fsub()`, `vfp_double_fmul()`, `vfp_double_fdiv()`
  - fused/multiply-accumulate variants `vfp_double_fmac()`, `vfp_double_fnmac()`, `vfp_double_fmsc()`, `vfp_double_fnmsc()`, `vfp_double_fnmul()`
  - comparisons `vfp_double_fcmp()`, `vfp_double_fcmpe()`, `vfp_double_fcmpz()`, `vfp_double_fcmpez()`
  - conversions `vfp_double_fcvts()`, `vfp_double_fuito()`, `vfp_double_fsito()`, `vfp_double_ftoui()`, `vfp_double_ftouiz()`, `vfp_double_ftosi()`, `vfp_double_ftosiz()`
- Dispatch tables:
  - `fops_ext[32]` for extended ops
  - `fops[16]` for main arithmetic opcodes
- Entry point:
  - `u32 vfp_double_cpdo(u32 inst, u32 fpscr)`
- Data structures:
  - `struct vfp_double`
  - local default quiet NaN `vfp_double_default_qnan`

## Control flow
- `vfp_double_cpdo()` is the decoder entry used for CPDO instructions targeting double precision. It extracts register indices and opcode fields from the instruction word, then dispatches through `fops` or `fops_ext`.
- Each operation unpacks source operands from VFP registers into `struct vfp_double`, classifies them, handles IEEE special cases first, performs the arithmetic/conversion, then normalizes and rounds the result through `vfp_double_normaliseround()`.
- `vfp_double_normaliseround()` is central: it normalizes the significand, handles underflow and overflow, chooses the rounding increment based on `FPSCR_RMODE_MASK`, sets inexact/overflow/underflow flags, then repacks and stores the final result with `vfp_put_double()`.
- NaN propagation follows either default-NaN or contemporary signaling semantics in `vfp_propagate_nan()`.
- Compare operations update FPSCR condition flags rather than a data register.

## Dependencies
- Shared emulator helpers from `vfp.h`.
- Instruction decoding macros and FPSCR/FPEXC helpers from `vfpinstr.h`.
- Architecture definitions from `<asm/vfp.h>` and `do_div` support from `<asm/div64.h>`.
- Register accessors in `vfphw.S`.

## Integration points
- Called from `vfp_emulate_instruction()` in `vfpmodule.c` when a bounced VFP CPDO instruction is double precision.
- Shares data-model and exception semantics with `vfpsingle.c`.
- Writes results directly into the architectural VFP register file through assembly helpers.

## Risks
- IEEE-754 emulation is inherently subtle; edge cases around denormals, signaling NaNs, rounding overflow, and integer conversions are high risk.
- The dispatch-table approach is compact but hard to audit if opcode assignments drift from architecture definitions.
- Bugs here may only surface on systems that trap for software assistance rather than in common hardware-fast paths.

## Test/build signals
- Builds as part of `vfpdouble.o`.
- Runtime confidence requires coverage for arithmetic, comparisons, conversion saturation, and exception flag behavior across all rounding modes.
- Failures would show up as wrong FP results, wrong FPSCR flags, or unexpected `SIGFPE` delivery paths from `vfpmodule.c`.
