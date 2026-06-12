# Research: sources/llvm-project/libc/src/stdfix/bitsuhr.cpp

## Purpose
Converts a `unsigned short fract` fixed-point value to its raw integer representation.

## Important APIs/Data Structures
Exports `uint_uhr_t bitsuhr(unsigned short fract f)` and uses `fixed_point::bitsfx<fixed, integer>`.

## Control Flow
The wrapper passes the fixed-point operand to bitsfx and returns the corresponding storage integer.

## Dependencies
Includes "bitsuhr.h", "include/llvm-libc-macros/stdfix-macros.h", "include/llvm-libc-types/uint_uhr_t.h", "src/__support/common.h", "src/__support/fixed_point/fx_bits.h", "src/__support/macros/config.h".

## Integration Points
This is a leaf entrypoint in the stdfix CMake matrix and integrates public fixed-point APIs with src/__support/fixed_point helpers.

## Risks
The fixed-point type and integer typedef must have matching width and signedness; raw representation APIs are ABI-sensitive.

## Test/Build Signals
The stdfix build is gated by LIBC_COMPILER_HAS_FIXED_POINT. Tests should cover type-specific boundary values, raw bit round-trips where applicable, and operation-specific numeric edge cases.
