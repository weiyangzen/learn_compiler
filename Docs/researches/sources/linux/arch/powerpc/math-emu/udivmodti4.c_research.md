# Research: sources/linux/arch/powerpc/math-emu/udivmodti4.c

## Purpose
Supplies a software helper for unsigned 128-bit division and remainder, adapted from libgcc-style soft-fp support. It exists so math emulation code can perform wide integer quotient/remainder work without relying on a compiler runtime outside the kernel tree.

## Important APIs/Data Structures
The only API is `_fp_udivmodti4(q, r, n1, n0, d1, d0)`. Important data items are the two-word quotient/remainder arrays and the soft-fp integer macros such as `udiv_qrnnd`, `umul_ppmm`, `sub_ddmmss`, and `__FP_CLZ`.

## Control Flow
The function branches first on whether the high divisor word is zero, then on whether normalization is required, and then on several quotient-estimation subcases. It normalizes operands when needed, computes one or two quotient digits, corrects overestimates, and finally stores the two-word quotient and remainder arrays.

## Dependencies
Depends entirely on `math-emu/soft-fp.h` macro machinery rather than normal C arithmetic helpers.

## Integration Points
This helper is not a trap handler itself; it is a support routine used by the wider soft-fp environment when a 128-bit unsigned divide/modulo primitive is needed.

## Risks
The code is dense, macro-heavy, and full of architecture-width assumptions, so portability and readability are the main risks. Intentional divide-by-zero paths are preserved from libgcc semantics and would be surprising if reused outside this narrow context.

## Test/Build Signals
No file-local tests or Kbuild special cases are present in the listed subset. Its build signal is simply that it lives in the math emulation directory and compiles as a normal object there.
