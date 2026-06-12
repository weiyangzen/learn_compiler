# Research: sources/llvm-project/libc/src/__support/CPP/type_traits/is_array.h

## Purpose
Classifies array types.

## Important APIs/Data Structures
`is_array<T>` and `_v`.

## Control Flow
Primary is false; unknown-bound and known-bound array specializations are true.

## Dependencies
Depends on true/false types and size_t.

## Integration Points
Used by decay and generic type handling.

## Risks
Reference-to-array is not array until references are removed by callers.

## Test/Build Signals
Static assertions for `T[]`, `T[N]`, and non-arrays.
