# Research: sources/llvm-project/libc/src/__support/FPUtil/nearest_integer.h

## Purpose
Selects or provides fast helpers for rounding float and double values to the nearest integer, with target-specific instruction implementations when available.

## Important APIs/Data Structures
The public APIs are `fputil::nearest_integer(float)` and `fputil::nearest_integer(double)`. The header conditionally includes x86_64 SSE4.2 or AArch64 implementations, uses GPU builtins, or falls back to constexpr add/subtract bias algorithms.

## Control Flow
Target feature macros choose the implementation at include time. The fallback checks whether the magnitude is below the integral precision limit, applies a large-power-of-two bias to round, then corrects by one when non-default rounding mode behavior makes the fast expression off by one.

## Dependencies
It depends on config, optimization macros, architecture macros, and CPU feature macros. Target-specific implementations add their own intrinsic dependencies.

## Integration Points
Math functions needing fast nearest-integer reduction include this wrapper and receive the best available implementation for the configured target.

## Risks
The fallback comments note the bias expression is naturally correct for round-to-nearest ties-to-even and only locally corrected for other rounding modes. Values at precision boundaries and non-default rounding modes are the main correctness risks. Target gating must match the instruction headers' requirements.

## Test/Build Signals
Tests should cover half-way cases, negative values, values around `2^24` and `2^53`, all rounding modes, and feature-specific builds for x86 SSE4.2, AArch64 FP, GPU, and generic fallback.
