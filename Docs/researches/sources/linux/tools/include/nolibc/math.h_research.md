# Research: sources/linux/tools/include/nolibc/math.h

## Purpose

`math.h` provides the tiny math subset nolibc currently supports: absolute-value helpers for floating types.

## Important APIs and Data Structures

The important APIs are inline `fabs()`, `fabsf()`, and `fabsl()`, each returning the nonnegative magnitude of its argument.

## Control Flow

Each helper compares the input with zero and returns either the input or its negation. There is no libm dependency and no special handling beyond the compiler's native floating semantics.

## Dependencies

The header includes `nolibc.h` and otherwise relies only on C floating types.

## Integration Points

It is included by the nolibc umbrella and supports simple programs that need `fabs*` without linking `libm`.

## Risks

This is not a complete math library. Edge cases such as NaN payload behavior, signed zero, and floating exceptions follow the simple comparison expression rather than a fully specified libm implementation.

## Test and Build Signals

Signals include direct inclusion builds, positive and negative value tests for float/double/long double, and compile checks that no libm symbols are required.
