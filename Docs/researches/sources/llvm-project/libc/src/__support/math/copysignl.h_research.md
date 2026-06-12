# Research: sources/llvm-project/libc/src/__support/math/copysignl.h

## Purpose
Provides the long double sign-copy operation backend.

## Important APIs/Data Structures
Exports `LIBC_INLINE` constexpr `long double copysignl(long double x, long double y)` returning x with y’s sign bit.

## Control Flow
There is no local branching; it delegates directly to `fputil::copysign(x, y)`.

## Dependencies
Depends on `FPUtil/ManipulationFunctions.h`, config macros, and format-specific type support where needed.

## Integration Points
This typed backend supports public copysign-family wrappers and keeps sign-bit manipulation in fputil unless a builtin is selected.

## Risks
Correctness depends on preserving payload/magnitude of x while copying only the sign bit from y, including NaNs and signed zeros. Builtin and fputil paths must agree.

## Test/Build Signals
Test signals include signed zeros, infinities, NaNs with payloads, normal/subnormal values, and both positive and negative y for long double.
