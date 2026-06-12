# Research: sources/llvm-project/libc/src/__support/FPUtil/x86_64/sqrt.h

## Purpose
Provides x86-64 SSE2 and x87 inline assembly specializations of `fputil::sqrt`.

## Important APIs/Data Structures
The file specializes `sqrt<float>` with `sqrtss`, `sqrt<double>` with `sqrtsd`, and `sqrt<long double>` with either `sqrtsd` for float64 long double or x87 `fsqrt` otherwise.

## Control Flow
After compile-time target validation, the specializations emit a single hardware square-root instruction and return the result. The generic sqrt template is included for the primary template declaration and fallback context.

## Dependencies
It depends on common/config macros, x86_64 and SSE2 CPU feature macros, type property macros for long double, and `generic/sqrt.h`.

## Integration Points
`FPUtil/sqrt.h` includes this header when builtin elementwise sqrt is unavailable and x86 SSE2 is available.

## Risks
Inline assembly constraints must match operand widths, especially the `long double` path when `long double` aliases double versus x87 float80. Hardware instructions govern rounding and exception behavior. The header rejects non-SSE2 configurations.

## Test/Build Signals
Tests should cover float, double, and both long double layouts; special values; fenv exceptions; all rounding modes; and builds where `__builtin_elementwise_sqrt` is unavailable so this path is exercised.
