# Research: sources/llvm-project/libc/src/stdfix/idivulr.cpp

## Purpose
Implements integer division result extraction for two `unsigned long fract` fixed-point operands.

## Important APIs/Data Structures
Exports `unsigned long int idivulr(unsigned long fract x, unsigned long fract y)` and delegates to `fixed_point::idiv<fixed, int>`.

## Control Flow
The wrapper passes x and y to fixed_point::idiv and returns the integer quotient-like result.

## Dependencies
Includes "idivulr.h", "include/llvm-libc-macros/stdfix-macros.h", "src/__support/common.h", "src/__support/fixed_point/fx_bits.h", "src/__support/macros/config.h".

## Integration Points
This is a leaf entrypoint in the stdfix CMake matrix and integrates public fixed-point APIs with src/__support/fixed_point helpers.

## Risks
Division by zero, signedness, and truncation behavior must match the fixed-point specification.

## Test/Build Signals
The stdfix build is gated by LIBC_COMPILER_HAS_FIXED_POINT. Tests should cover type-specific boundary values, raw bit round-trips where applicable, and operation-specific numeric edge cases.
