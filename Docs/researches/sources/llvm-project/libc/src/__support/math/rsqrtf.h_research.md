# Research: sources/llvm-project/libc/src/__support/math/rsqrtf.h

## Purpose
`rsqrtf.h` implements the single-precision reciprocal square root helper `rsqrtf(float x)`, returning `1 / sqrt(x)` with libc exception and errno behavior for invalid domains and division by zero.

## Important APIs/Data Structures
The public API is `LIBC_INLINE float rsqrtf(float x)`. It uses `FPBits<float>` for classification and delegates square root to `fputil::sqrt<double>` after casting the input to double, then casts the reciprocal back to float.

## Control Flow
The function first handles zero, infinity, NaN, and negative inputs. NaNs are propagated or quieted, zero raises divide-by-zero and returns signed infinity, negative finite inputs raise invalid and return quiet NaN, and positive infinity returns zero. Positive finite nonzero inputs take the simple `1.0 / sqrt(double(x))` path.

## Dependencies
Dependencies include errno and fenv macros, `FEnvImpl`, `FPBits`, `cast`, `sqrt`, and optimization macros.

## Integration Points
This header backs a libc reciprocal-square-root entry point and relies on the general FPUtil square-root implementation rather than a specialized approximation table.

## Risks
The TODO notes the lack of a float-only approximation when double FPU support is unavailable. Correct exception behavior depends on the early classification path, and the final cast must preserve correct rounding for float results.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. Tests should cover zero sign handling, negative finite values, infinities, signaling and quiet NaNs, representative positive finite values, and targets without native double assumptions if supported.
