# Research: sources/llvm-project/libc/src/stdfix/sqrtuhk.cpp

## Purpose
Implements square root for `unsigned short accum` or integer-to-fixed-point inputs.

## Important APIs/Data Structures
Exports `unsigned short accum sqrtuhk(unsigned short accum x)` and delegates to fixed_point sqrt helpers.

## Control Flow
Normal sqrt wrappers call fixed_point::sqrt. Integer-source wrappers choose fixed_point::isqrt_fast under LIBC_FAST_MATH or fixed_point::isqrt otherwise.

## Dependencies
Includes "sqrtuhk.h", "src/__support/common.h", "src/__support/fixed_point/sqrt.h", "src/__support/macros/config.h".

## Integration Points
This is a leaf entrypoint in the stdfix CMake matrix and integrates public fixed-point APIs with src/__support/fixed_point helpers.

## Risks
Fast-math and precise paths must agree within expected bounds; unsigned-only domain assumptions are important.

## Test/Build Signals
The stdfix build is gated by LIBC_COMPILER_HAS_FIXED_POINT. Tests should cover type-specific boundary values, raw bit round-trips where applicable, and operation-specific numeric edge cases.
