# Research: sources/llvm-project/libc/src/__support/CPP/type_traits/is_convertible.h

## Purpose
Checks implicit convertibility from one type to another.

## Important APIs/Data Structures
`is_convertible<From, To>` and `_v`.

## Control Flow
Uses SFINAE tests for returnability and conversion in an unevaluated context.

## Dependencies
Depends on declval and bool constants.

## Integration Points
Used by functional callback constraints and span-like conversions.

## Risks
Void, arrays, functions, and access-control cases are subtle.

## Test/Build Signals
Static assertions for widening, narrowing, explicit-only, and unrelated types.
