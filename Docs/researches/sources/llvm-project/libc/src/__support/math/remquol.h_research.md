# Research: sources/llvm-project/libc/src/__support/math/remquol.h

## Purpose
`sources/llvm-project/libc/src/__support/math/remquol.h` provides the inline `remquol(long double x, long double y, int *exp)` implementation. It exposes both the IEEE-style remainder and selected quotient bits through the caller-provided integer pointer.

## Important APIs/Data Structures
The public API is `LIBC_INLINE constexpr long double remquol(long double x, long double y, int *exp)`. It dereferences `exp` and forwards that reference to `fputil::remquo`; there are no local tables. It is always visible for the configured libc namespace, subject to the normal header guard.

## Control Flow
Control flow is a single forwarder: dereference `exp`, call `fputil::remquo(x, y, *exp)`, and return the remainder. All sign, quotient, exceptional, and rounding details live in `DivisionAndRemainderOperations.h`.

## Dependencies
This header depends on `src/__support/FPUtil/DivisionAndRemainderOperations.h` and `src/__support/macros/config.h`; type-specific variants include their float16, bfloat16, or float128 support headers as required.

## Integration Points
It is paired with the `remainder` wrapper family and provides the quotient-preserving API used by libc's public `remquo*` symbols. It relies on FPUtil as the single source of truth for quotient extraction.

## Risks
The caller pointer is assumed valid; this wrapper does not guard null pointers. Any mismatch between `remquol` availability and `long double` support macros would surface as missing symbols or compile failures. Behavioral fixes should be made in FPUtil unless they are strictly signature adaptation issues.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. Tests should exercise quotient signs and low bits in addition to the returned remainder, with special coverage for NaN, infinity, zero divisor, and signed-zero cases.
