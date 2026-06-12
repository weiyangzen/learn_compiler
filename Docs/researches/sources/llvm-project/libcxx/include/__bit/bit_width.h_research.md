# Research: sources/llvm-project/libcxx/include/__bit/bit_width.h

## Purpose

Implements C++20 `std::bit_width`, the number of bits required to represent an unsigned integer value.

## Important APIs and Data Structures

Defines public `bit_width(__unsigned_integer)` returning `int`.

## Control Flow

The function returns zero for input zero and otherwise returns `__bit_log2(t) + 1`.

## Dependencies

Depends on `__bit/bit_log2.h`, integer traits, and config. Most dependencies are libc++ configuration, C++ standard-version gates, integer concepts or traits, and compiler builtins. These headers integrate through `<bit>` and through other libc++ internals that need small constexpr bit primitives.

## Integration Points

Exposed through `<bit>` and used with other bit sizing helpers such as `bit_floor` and `bit_ceil`.

## Risks

Return type and zero behavior must match the standard. Internal `__bit_log2` must not be called with zero.

## Test/Build Signals

Tests should cover zero, every single-bit position, maximum values, small unsigned types, and constexpr contexts.
