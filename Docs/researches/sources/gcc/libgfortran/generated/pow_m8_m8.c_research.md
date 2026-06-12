# Research: sources/gcc/libgfortran/generated/pow_m8_m8.c

## Purpose
Implements the libgfortran runtime helper for the intrinsic power operator on an unsigned 8-byte base with an unsigned 8-byte exponent. The file is generated and only builds when `HAVE_GFC_UINTEGER_8` is defined for both operand kinds.

## Important APIs/Data Structures
The exported entry point is `GFC_UINTEGER_8 pow_m8_m8 (GFC_UINTEGER_8 x, GFC_UINTEGER_8 n)`, backed by the local `power_simple_m8_m8` helper. It uses `GFC_UINTEGER_8`, `export_proto`, and the feature guards supplied by `libgfortran.h`.

## Control Flow
The function first handles exponent-zero and base-zero cases. For odd bases it masks the exponent with `(GFC_UINTEGER_8) (-1) / 2` before using the binary exponentiation helper; for even bases it returns `0` when the exponent exceeds the bit width and otherwise runs the same multiply-square loop.

## Dependencies
The implementation depends on `libgfortran.h` for typedefs and symbol-export plumbing. It also assumes standard unsigned wraparound so repeated multiplication behaves as arithmetic modulo `2^64`.

## Integration Points
This helper is one member of libgfortran's generated unsigned-power family and is meant to be referenced by compiler-lowered code for the matching kind combination. The naming convention encodes both operand kinds, so call sites bind directly to the symbol.

## Risks
The odd-base fast path is mathematically specialized to powers modulo `2^m`, so any mismatch between type width and the reduction logic would be serious. There is no explicit error handling for unusually large exponents beyond the even-base shortcut, and `0**0` still resolves to `1` through the exponent-zero case.

## Test/Build Signals
There is no file-local self-test or debug instrumentation. The feature guard controls whether the helper is emitted on a target, and runtime confidence depends on generated-intrinsic coverage elsewhere in libgfortran.
