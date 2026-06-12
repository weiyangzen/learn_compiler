# Research: sources/linux/arch/x86/math-emu/poly_2xm1.c

## Purpose
Approximates `2^x - 1` for the x87 `f2xm1` instruction using higher-precision polynomial arithmetic on the emulator's `Xsig` representation.

## Important APIs/Data Structures
The exported routine is `poly_2xm1(u_char sign, FPU_REG *arg, FPU_REG *result)`. Important local data are the polynomial coefficient table `lterms[]`, the leading-term `hiterm`, and quarter-interval adjustment constants `shiftterm0..3`.

## Control Flow
The function first validates that the normalized argument magnitude is below 1, then shifts/slices the interval so the polynomial sees a small argument. It evaluates the series with `polynomial_Xsig()`, multiplies by the argument and leading term, applies quarter-interval identities when needed, handles negative inputs through `f(-x) = -f(x)/(1+f(x))`, then rounds and writes the result back into `st(0)`.

## Dependencies
Depends on `poly.h` for `Xsig` math, `control_w.h` for `FULL_PRECISION`, rounding/shift helpers such as `FPU_shrx()`, `mul_Xsig_Xsig()`, `shr_Xsig()`, `round_Xsig()`, `div_Xsig()`, and x87 tag/rounding support from `fpu_emu.h`.

## Integration Points
This is called from `fpu_trig.c`'s `f2xm1` handler after `FPU_to_exp16()` normalization. It is one specialized piece of the emulator's transcendental approximation stack.

## Risks
The approximation is mathematically intricate and depends on several staged identities plus nontrivial rounding behavior. Any coefficient, shift-slice, or sign-handling mistake would show up as subtle transcendental drift rather than obvious failures.

## Test/Build Signals
No tests are present. The file includes a `PARANOID` internal error `0x127` for impossible argument ranges, which is the local runtime assertion signal.
