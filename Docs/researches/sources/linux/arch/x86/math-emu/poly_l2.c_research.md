# Research: sources/linux/arch/x86/math-emu/poly_l2.c

## Purpose
Provides the logarithm approximation code used by the x87 emulator for `log2(x)`-style operations, including the `fyl2x` and `fyl2xp1` families.

## Important APIs/Data Structures
- `poly_l2()` computes `st(1) * log2(st(0))`.
- `poly_l2p1()` computes `st(1) * log2(st(0)+1)` and returns a status code.
- `log2_kernel()` is the internal fixed-point kernel that approximates `log2(1+x)` on a reduced interval.
- Uses `FPU_REG`, `Xsig`, the local `logterms[]` coefficient table, and the `leadterm` constant.

## Control Flow
- `poly_l2()` first rewrites the input into a value near 1.0, either treating it as `1+u` or `1-u`, then calls `log2_kernel()` unless the normalized delta is zero.
- The kernel maps the reduced argument to a ratio form, squares it, evaluates a polynomial in fixed point, then combines the polynomial result with a leading linear term.
- The caller combines the fractional result with the integer exponent contribution, multiplies by `st(1)`, rounds, and stores back to `st(1)`.
- `poly_l2p1()` uses the same kernel for small magnitudes and falls back to exception/flag handling when `|st0|` is too large or negative.

## Dependencies
- Includes `exception.h`, `reg_constant.h`, `fpu_emu.h`, `fpu_system.h`, `control_w.h`, and `poly.h`.
- Depends on `norm_Xsig()`, `shr_Xsig()`, `polynomial_Xsig()`, `mul_Xsig_Xsig()`, `round_Xsig()`, `FPU_round()`, and exception helpers.

## Integration Points
- Consumes `st(0)` and `st(1)` in the same style as x87 stack-based transcendental instructions.
- Uses `FPU_copy_to_reg1()` for the exact-zero result path and updates `st(1)` tags through `FPU_settagi()`.

## Risks
- The code mixes polynomial approximation with explicit 80486-compatibility behavior, so there are intentionally non-obvious flag choices.
- `poly_l2p1()` has special handling for large negative inputs and can diverge from mathematically obvious behavior in the presence of emulation-compatibility macros like `PECULIAR_486`.
- The interval reduction logic is tightly coupled to hard-coded thresholds and fixed-point scaling.

## Test/Build Signals
- No direct selftests in the file; confidence comes from emulator instruction tests for `fyl2x`/`fyl2xp1`.
- `PARANOID` blocks provide internal sanity checks only in debug-style builds.
