# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/easily-swappable-parameters-implicits.c

## Purpose
This C test covers implicit-conversion modeling for `bugprone-easily-swappable-parameters`.

## Important APIs/Data Structures
It defines pointer/array parameters, numeric pairs, unscoped enums, and a pointer-conversion no-warning case.

## Control Flow
Functions are independent fixtures. Several bodies explicitly call themselves with swapped arguments to demonstrate that the conversion is accepted by C.

## Dependencies
It uses `%check_clang_tidy`, C language mode, and `-Wno-error=incompatible-pointer-types`.

## Integration Points
The test exercises C array-to-pointer adjustment, arithmetic conversions, enum conversions, and the rule that pointer conversions already diagnosed by the compiler should not become checker warnings.

## Risks
C and C++ implicit conversion rules differ. Applying C++ enum or pointer behavior here would change expected warnings.

## Test/Build Signals
The `RUN` line enables `ModelImplicitConversions: 1` and disables qualifier mixing. Expected diagnostics include "convertible types" and conversion notes.
