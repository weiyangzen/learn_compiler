# Research: sources/llvm-project/libc/src/__support/CPP/type_traits/is_floating_point.h

## Purpose
Classifies floating-point types supported by libc.

## Important APIs/Data Structures
`is_floating_point<T>` and `_v`.

## Control Flow
Matches unqualified type against float, double, long double, and configured extended floating types.

## Dependencies
Depends on type property macros and cv removal.

## Integration Points
Used by arithmetic traits, stringstream constraints, math code.

## Risks
Extended type availability varies by compiler/target.

## Test/Build Signals
Static assertions for standard and configured extended float types.
