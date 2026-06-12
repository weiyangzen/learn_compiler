# Research: sources/llvm-project/libc/src/__support/math/sincosf16_utils.h

## Purpose
`sincosf16_utils.h` provides shared half-precision sine/cosine and sine-pi/cosine-pi utilities. It keeps half trig implementations small by evaluating in float with compact tables.

## Important APIs/Data Structures
The file defines a 64-entry `SIN_K_PI_OVER_32` float table and helpers `range_reduction_sincospif16`, `range_reduction_sincosf16`, `sincosf16_poly_eval`, `sincosf16_eval`, and `sincospif16_eval`.

## Control Flow
Range reducers compute an integer multiple `k` and residual `y` for either raw radians or pi-scaled inputs. The polynomial helper evaluates local sine and cosine-minus-one approximations, combines them with table values, and returns components for half callers.

## Dependencies
Dependencies are `PolyEval`, `nearest_integer`, common support, and config macros.

## Integration Points
`sinf16.h` includes this file for half sine evaluation, and the same helpers can support half cosine or sincos entry points outside the listed set.

## Risks
Half precision makes exhaustive testing possible, but table indexing and residual range still need care. Pi-scaled and radian reducers have different scaling assumptions and should not be interchanged.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. Builds must enable `LIBC_TYPES_HAS_FLOAT16`; exhaustive half-domain tests and pi-scaled endpoint tests are the best validation signals.
