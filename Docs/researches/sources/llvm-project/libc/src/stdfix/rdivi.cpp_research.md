# Research: sources/llvm-project/libc/src/stdfix/rdivi.cpp

## Purpose
Implements fract division from integer numerator and denominator.

## Important APIs/Data Structures
Exports `fract rdivi(int a, int b)` and delegates to `fixed_point::divi<fract>`.

## Control Flow
The wrapper passes a and b to divi and returns the fixed-point quotient.

## Dependencies
Includes "rdivi.h", "include/llvm-libc-macros/stdfix-macros.h", "src/__support/common.h", "src/__support/fixed_point/fx_bits.h", "src/__support/macros/config.h".

## Integration Points
This is a leaf entrypoint in the stdfix CMake matrix and integrates public fixed-point APIs with src/__support/fixed_point helpers.

## Risks
Division by zero and rounding/truncation behavior must match stdfix expectations.

## Test/Build Signals
The stdfix build is gated by LIBC_COMPILER_HAS_FIXED_POINT. Tests should cover type-specific boundary values, raw bit round-trips where applicable, and operation-specific numeric edge cases.
