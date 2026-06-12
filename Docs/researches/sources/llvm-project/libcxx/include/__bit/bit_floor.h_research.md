# Research: sources/llvm-project/libcxx/include/__bit/bit_floor.h

## Purpose

Implements C++20 `std::bit_floor`, returning the largest power of two not greater than an unsigned integer.

## Important APIs and Data Structures

Defines public `bit_floor(__unsigned_integer)` using internal `std::__bit_log2`.

## Control Flow

The function special-cases zero to return zero, otherwise computes the integer log2 and shifts `1` by that exponent.

## Dependencies

Depends on `__bit/bit_log2.h`, integer traits, and libc++ config. Most dependencies are libc++ configuration, C++ standard-version gates, integer concepts or traits, and compiler builtins. These headers integrate through `<bit>` and through other libc++ internals that need small constexpr bit primitives.

## Integration Points

Part of `<bit>` and usable by power-of-two normalization logic in library internals and user code.

## Risks

The only meaningful edge risk is preserving the zero special case; calling `__bit_log2(0)` would violate its assertion precondition.

## Test/Build Signals

Tests should cover zero, one, powers of two, values between powers, all unsigned widths, and constexpr evaluation.
