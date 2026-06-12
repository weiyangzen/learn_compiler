# Research: sources/linux/arch/x86/math-emu/fpu_trig.c

## Purpose
Implements the emulator's transcendental and special numeric x87 instructions, including trigonometric functions, `f2xm1`, `fprem`, logarithmic helpers, `fsqrt`, `frndint`, `fscale`, and compound ops like `fsincos`.

## Important APIs/Data Structures
Public handlers are `FPU_triga()` and `FPU_trigb()`, which dispatch through `trig_table_a[]` and `trig_table_b[]`. Important internals include `trig_arg()` for argument reduction, `rem_kernel()`/`do_fprem()` for remainder computation, and instruction helpers such as `fptan()`, `fxtract()`, `fyl2x()`, `fpatan()`, `fyl2xp1()`, and `fscale()`.

## Control Flow
Most handlers begin by classifying `st(0)`/`st(1)` tags and resolving denormal/NaN/infinity cases through `errors.c` helpers. For finite inputs, paths typically convert operands into the emulator's internal exponent format, perform argument reduction or polynomial evaluation, then round, set condition codes, and optionally push/pop stack entries according to x87 semantics.

## Dependencies
Depends on nearly the full numeric support stack: `fpu_emu.h`, `control_w.h`, `status_w.h`, `reg_constant.h`, the polynomial helpers (`poly_sine`, `poly_cos`, `poly_tan`, `poly_l2`, `poly_l2p1`, `poly_2xm1`), and low-level arithmetic primitives such as `FPU_u_div()`, `FPU_round()`, and `wm_sqrt()`.

## Integration Points
This file is the high-level numeric layer above the generic arithmetic back ends. `fpu_entry.c` routes specific transcendental opcodes here, and these handlers in turn compose many lower-level helpers across the subsystem.

## Risks
This is the numerically densest file in the subset. Exact x87 corner-case behavior, precision flags, quadrant reduction, and masked exception priorities all matter; regressions can be subtle numerical drift rather than obvious crashes.

## Test/Build Signals
No direct tests are embedded. Strong build/runtime signals include the explicit dispatch tables, many `PARANOID` internal error sites, and dense use of specialized polynomial/back-end helpers that would fail fast if interfaces drift.
