# Research: sources/llvm-project/libcxx/include/__bit/bit_log2.h

## Purpose

Provides an internal constexpr integer base-2 logarithm helper for unsigned-like values.

## Important APIs and Data Structures

Defines `std::__bit_log2(_Tp)` returning `digits - 1 - __countl_zero(t)` after asserting that `t != 0`.

## Control Flow

The helper assumes a nonzero input, counts leading zero bits, and converts that into the index of the most significant set bit.

## Dependencies

Depends on assertions, `__bit/countl.h`, integer traits, and `<limits>`. Most dependencies are libc++ configuration, C++ standard-version gates, integer concepts or traits, and compiler builtins. These headers integrate through `<bit>` and through other libc++ internals that need small constexpr bit primitives.

## Integration Points

Used by `bit_floor` and `bit_width`, and indirectly by callers that need bit-position calculations.

## Risks

It has a strict nonzero precondition. Any new caller must guard zero explicitly or it will trip assertions and may compute nonsensical values in unchecked builds.

## Test/Build Signals

Tests should verify exact results for each set-bit position, zero precondition assertion coverage, and constexpr operation across unsigned integer sizes.
