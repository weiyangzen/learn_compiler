# Research: sources/llvm-project/libc/src/__support/CPP/type_traits/is_complex.h

## Purpose
Classifies supported C/C++ complex types.

## Important APIs/Data Structures
`is_complex<T>`, `_v`, and helper `is_complex_type_same`.

## Control Flow
Compile-time comparison strips qualifiers and matches against configured complex type spellings.

## Dependencies
Depends on complex type property macros and cv removal.

## Integration Points
Used where libc math distinguishes complex scalar categories.

## Risks
Availability depends on compiler/language complex type support macros.

## Test/Build Signals
Static assertions under complex-enabled configurations.
