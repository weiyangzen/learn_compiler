# Research: sources/gcc/libgfortran/generated/pow_r10_i8.c

## Purpose
Implements the libgfortran helper for `REAL(10) ** INTEGER(8)` with a generated exponentiation-by-squaring routine. It is only compiled when `HAVE_GFC_REAL_10` and `HAVE_GFC_INTEGER_8` are both present.

## Important APIs/Data Structures
The exported function is `GFC_REAL_10 pow_r10_i8 (GFC_REAL_10 a, GFC_INTEGER_8 b)`. The routine keeps an accumulator `pow`, a mutable base `x`, a signed exponent `n`, and an unsigned loop variable `GFC_UINTEGER_8 u`.

## Control Flow
After seeding `pow = 1`, the function treats zero exponent as a trivial result. Negative exponents trigger reciprocal-base setup and unsigned magnitude extraction, after which the binary-method loop multiplies on set bits and squares the base until `u` shifts down to zero.

## Dependencies
The implementation depends on `libgfortran.h` for kind aliases and symbol export declarations. It leaves all floating-point exception behavior to the underlying hardware and C runtime environment.

## Integration Points
This symbol is wired into the generated real-power helper family used by compiler-lowered Fortran `**` operations. Its name captures the operand kinds, allowing direct linking from code generation.

## Risks
The conversion step `u = -n` has the usual signed-minimum corner case for an `INTEGER(8)` exponent. The reciprocal setup for negative exponents can also surface division-by-zero and nonfinite propagation without any libgfortran-side diagnostic.

## Test/Build Signals
There are no local test hooks, logging paths, or assertions. Presence in a build depends on the feature macros for the relevant kinds, and correctness is expected to be covered by higher-level runtime tests.
