# Research: sources/gcc/libgfortran/generated/pow_r17_i4.c

## Purpose
Implements the generated libgfortran helper for `REAL(17) ** INTEGER(4)`. The source is conditionally compiled only when `HAVE_GFC_REAL_17` and `HAVE_GFC_INTEGER_4` are both available.

## Important APIs/Data Structures
The public symbol is `GFC_REAL_17 pow_r17_i4 (GFC_REAL_17 a, GFC_INTEGER_4 b)`. Internally the function uses a running accumulator `pow`, a mutable base `x`, a signed exponent `n`, and an unsigned copy `GFC_UINTEGER_4 u`.

## Control Flow
The helper starts with multiplicative identity `1` and skips all work for a zero exponent. Otherwise it optionally inverts the base for negative exponents and then performs the standard low-bit test, multiply, shift, and square loop until the exponent magnitude reaches zero.

## Dependencies
`libgfortran.h` provides the exported type names and declaration macros used here. Exceptional floating behavior is inherited directly from the platform math environment.

## Integration Points
This file is one specialized endpoint in libgfortran's power-helper matrix and is referenced directly by compiler-lowered code for the matching kind pair. Its generated naming scheme is the main integration contract.

## Risks
The negative-exponent conversion uses `u = -n`, which is unsafe for the smallest `INTEGER(4)` value. The code also contains no branch to trap division by zero or to stabilize overflow, so edge behavior follows raw floating semantics.

## Test/Build Signals
No self-tests or assertions appear in the file. The feature guard decides whether the helper is emitted, and all meaningful verification must happen in external intrinsic tests.
