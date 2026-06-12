# Research: sources/llvm-project/libc/src/__support/math/sinpif.h

## Purpose
`sinpif.h` implements `math::sinpif(float x)`, computing `sin(pi * x)` directly. This avoids multiplying by an approximate pi in callers and gives special-case behavior for integer and half-integer arguments.

## Important APIs/Data Structures
The public API is `LIBC_INLINE float sinpif(float x)`. It uses `FPBits<float>`, `PolyEval`, `multiply_add`, fenv support, and the pi-scaled evaluation helpers from `sincosf_utils.h`.

## Control Flow
The function classifies small, finite, integer, special, and NaN/infinity inputs. For reducible finite values it reduces the pi-scaled argument with `range_reduction_sincospi`/`sincospif_eval`, evaluates local polynomial pieces, and combines them with table values. Integer inputs produce signed zero as required by sine periodicity.

## Dependencies
Dependencies include `sincosf_utils.h`, fenv support, `FPBits`, `PolyEval`, `multiply_add`, common support, config, and optimization macros.

## Integration Points
It reuses the single-precision sincos table and polynomial machinery but with a different range reducer for arguments already scaled by pi. It complements `sinf` where the input is in radians.

## Risks
Integer and half-integer boundaries are the main semantic risk because `sin(pi*x)` has exact zeros and extrema that should not depend on an inexact pi multiplication. Large finite inputs need careful parity handling.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. Tests should emphasize integer, half-integer, and large-magnitude float inputs, plus NaNs/infinities, signed zeros, and comparison with high-precision `sin(pi*x)` references.
