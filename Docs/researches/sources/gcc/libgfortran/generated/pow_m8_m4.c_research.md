# Research: sources/gcc/libgfortran/generated/pow_m8_m4.c

## Purpose
Implements the libgfortran runtime helper for the intrinsic power operator on an unsigned 8-byte base with an unsigned 4-byte exponent. The file is generated and only builds when `HAVE_GFC_UINTEGER_8` and `HAVE_GFC_UINTEGER_4` are available.

## Important APIs/Data Structures
The exported entry point is `GFC_UINTEGER_8 pow_m8_m4 (GFC_UINTEGER_8 x, GFC_UINTEGER_4 n)`, with a private helper `power_simple_m8_m4`. It relies on `GFC_UINTEGER_*` typedefs, `export_proto`, and feature macros from `libgfortran.h`.

## Control Flow
`pow_m8_m4` returns `1` for exponent zero and `0` for a zero base with nonzero exponent. Odd bases take a reduced exponent path using `n & mask` before calling `power_simple_m8_m4`; even bases larger than the machine bit width short-circuit to `0`, otherwise they also use binary exponentiation in `power_simple_m8_m4`.

## Dependencies
The code depends entirely on `libgfortran.h` for integer kind aliases and symbol export macros. Its arithmetic assumptions also depend on C unsigned wraparound matching modulo `2^64` behavior.

## Integration Points
This symbol is part of the generated `pow_*` family that the Fortran front end can reference when lowering unsigned exponentiation to libgfortran helpers. The helper is selected by kind-specific naming rather than runtime dispatch.

## Risks
Correctness depends on modulo arithmetic semantics and on the Euler-theorem reduction used for odd bases. The implementation intentionally returns `1` for `0**0` because the exponent-zero check runs first, and it does not perform any diagnostic checking beyond the even-base overflow shortcut.

## Test/Build Signals
The file has no local assertions or tests. Build presence is gated by the unsigned-kind feature macros, and behavioral validation must come from the wider libgfortran intrinsic test suite.
