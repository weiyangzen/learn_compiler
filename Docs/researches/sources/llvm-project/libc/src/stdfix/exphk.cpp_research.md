# Research: sources/llvm-project/libc/src/stdfix/exphk.cpp

## Purpose
Implements fixed-point exponential for `short accum` values using range reduction and lookup tables.

## Important APIs/Data Structures
Exports `short accum exphk(short accum x)` and uses FXRep storage, cpp::bit_cast, EXP_HI/EXP_MID tables, and fixed-point arithmetic.

## Control Flow
The function saturates large positive inputs to FXRep::MAX, underflows small inputs to FXRep::ZERO, rounds x to a table grid, splits x into hi/mid/lo, multiplies table approximations, and applies a low-order correction polynomial.

## Dependencies
Includes "exphk.h", "src/__support/CPP/bit.h", "src/__support/common.h", "src/__support/fixed_point/fx_bits.h", "src/__support/macros/config.h".

## Integration Points
This is a leaf entrypoint in the stdfix CMake matrix and integrates public fixed-point APIs with src/__support/fixed_point helpers.

## Risks
Approximation accuracy, saturation thresholds, table indexing, and fixed-point shift rounding are the dominant risks.

## Test/Build Signals
The stdfix build is gated by LIBC_COMPILER_HAS_FIXED_POINT. Tests should cover type-specific boundary values, raw bit round-trips where applicable, and operation-specific numeric edge cases.
