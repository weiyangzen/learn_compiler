# Research: sources/llvm-project/libc/src/__support/math/remainderf128.h

## Purpose
`sources/llvm-project/libc/src/__support/math/remainderf128.h` provides the inline `remainderf128(float128 x, float128 y)` implementation for the libc math support layer. It is a thin type-specific adapter around the shared FPUtil remainder-with-quotient operation, discarding the quotient bits required by `remquo`.

## Important APIs/Data Structures
The public API is `LIBC_INLINE constexpr float128 remainderf128(float128 x, float128 y)`. The only local state is an `int quotient` temporary passed to `fputil::remquo`; no lookup table or custom data structure is defined here. It is compiled only when `LIBC_TYPES_HAS_FLOAT128` is available via the float128 type header.

## Control Flow
The function initializes a quotient accumulator, calls `fputil::remquo(x, y, quotient)`, and returns the remainder result directly. Exceptional handling for zero divisors, infinities, NaNs, signed zeros, and quotient rounding is delegated to `DivisionAndRemainderOperations.h`.

## Dependencies
This header depends on `src/__support/FPUtil/DivisionAndRemainderOperations.h` and `src/__support/macros/config.h`; `f128` variants also include the type-enabling macro or type header when needed.

## Integration Points
It is the implementation header consumed by the exported `remainderf128` math entry point and shares semantics with the corresponding `remquo` wrapper. Keeping this file trivial ensures all remainder-family behavior remains centralized in FPUtil.

## Risks
The major risk is semantic drift if this wrapper stops using the shared `fputil::remquo` path. The pointer-free local quotient is intentionally ignored, so any future need for quotient bits belongs in `remquo`, not this file. Availability gates for `float128` must match the rest of the libc type support.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. For this wrapper, the most direct tests compare `remainderf128` against remainder conformance cases while separately verifying that quotient-bearing behavior remains covered through `remquo` tests.
