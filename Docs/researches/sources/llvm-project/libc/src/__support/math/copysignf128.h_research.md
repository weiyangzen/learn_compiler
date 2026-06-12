# Research: sources/llvm-project/libc/src/__support/math/copysignf128.h

## Purpose
Provides the float128 sign-copy operation backend.

## Important APIs/Data Structures
Exports `LIBC_INLINE` constexpr `float128 copysignf128(float128 x, float128 y)` returning x with y’s sign bit.

## Control Flow
There is no local branching; it delegates directly to `fputil::copysign(x, y)`.

## Dependencies
Depends on `FPUtil/ManipulationFunctions.h`, config macros, and format-specific type support where needed.

## Integration Points
This typed backend supports public copysign-family wrappers and keeps sign-bit manipulation in fputil unless a builtin is selected.

## Risks
Correctness depends on preserving payload/magnitude of x while copying only the sign bit from y, including NaNs and signed zeros. Builtin and fputil paths must agree.

## Test/Build Signals
Test signals include signed zeros, infinities, NaNs with payloads, normal/subnormal values, and both positive and negative y for float128.
