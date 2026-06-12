# Research: sources/linux/arch/x86/math-emu/reg_constant.c

## Purpose
Defines the emulator’s built-in floating-point constants and the dispatcher used to implement x87 `fld1`, `fldpi`, `fldz`, and related constant-load instructions.

## Important APIs/Data Structures
- Defines `CONST_1`, `CONST_PI`, `CONST_PI2`, `CONST_PI4`, `CONST_PI2extra`, `CONST_Z`, `CONST_QNaN`, and `CONST_INF`.
- Internal helpers `fld_const()`, `fld1()`, `fldl2t()`, `fldl2e()`, `fldpi()`, `fldlg2()`, `fldln2()`, `fldz()`, and `FPU_RC_illegal()` implement the instruction variants.
- Exports `fconst()`, which indexes `constants_table[]` by `FPU_rm`.

## Control Flow
- `fconst()` selects the constant-load operation from the ModRM extension field.
- `fld_const()` checks for stack overflow, pushes a new x87 stack slot, copies the base constant, applies a small low-word adjustment for rounding-mode compatibility, sets the tag, and clears `C1`.
- Individual `fld*()` wrappers choose the per-rounding-mode low-word adjustment needed to match hardware for each constant.

## Dependencies
- Includes `fpu_system.h`, `fpu_emu.h`, `status_w.h`, `reg_constant.h`, and `control_w.h`.
- Uses stack helpers like `push()`, `reg_copy()`, `FPU_settag0()`, and `FPU_stack_overflow()`.

## Integration Points
- Supplies canonical constants to the rest of `math-emu`; other files include `reg_constant.h` and directly reference `CONST_*`.
- `fconst()` is instruction-facing and depends on the current emulator decode state through `FPU_rm`.

## Risks
- The low-word rounding adjustments are tiny but architecturally visible; a one-bit mistake changes constant loads under non-default rounding modes.
- This file is also the home of `CONST_PI2extra`, which other transcendental code uses for extended-precision correction.
- The constant table silently treats any unsupported ModRM encoding as `FPU_illegal()`.

## Test/Build Signals
- No in-file tests.
- Build/link success matters because these constants are referenced widely across `math-emu`; instruction-level tests for `fld*` constants provide runtime validation.
