# Research: sources/llvm-project/libc/src/__support/math/sqrtl.h

## Purpose
provides the inline libc math implementation for `sqrtl` on `long double` by delegating square-root semantics to the shared floating-point utility layer. It is conditionally compiled for the relevant target format.

## Important APIs/Data Structures
`math::sqrtl(long double)` is the exported inline function and calls `fputil::sqrt<long double>`. Format-specific wrappers also include the necessary type definitions or feature macros.

- Includes: `"src/__support/FPUtil/sqrt.h"`, `"src/__support/macros/config.h"`.
- Visible symbols detected in this file: `sqrtl`.
- Feature/config gates present: `LIBC_TYPES_LONG_DOUBLE_IS_DOUBLE_DOUBLE`.

## Control Flow
The wrapper has a single control path: receive the value, forward it to the generic `fputil::sqrt` specialization, and return the result. Any NaN, infinity, negative-input, subnormal, rounding, or exception behavior is owned by the shared utility implementation.

## Dependencies
It depends on `src/__support/FPUtil/sqrt.h` plus format-specific support such as `bfloat16`, float16 feature macros, or long-double configuration macros.

## Integration Points
This header is the implementation body used by the public `sqrtl` entrypoint and keeps the public math header thin while centralizing sqrt behavior in `fputil`.

## Risks
Risks are mainly integration risks: missing feature guards, incorrect type specialization, or divergence if `fputil::sqrt` changes behavior for one format.

## Test/Build Signals
Build signals are successful format-enabled and format-disabled builds. Test signals should come from the public sqrt tests for special values, rounding modes, subnormals, signed zero, and negative-domain exceptions.
