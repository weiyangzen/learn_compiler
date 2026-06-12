# Research: sources/llvm-project/libcxx/include/__bit/blsr.h

## Purpose

Provides internal helpers that clear the least significant set bit of an unsigned value.

## Important APIs and Data Structures

Defines overloads of `std::__libcpp_blsr` for `unsigned`, `unsigned long`, and `unsigned long long`, all returning `x & (x - 1)`.

## Control Flow

Each overload performs one arithmetic-and-bitwise expression. For zero input the unsigned wraparound expression still yields zero.

## Dependencies

Depends only on libc++ config. Most dependencies are libc++ configuration, C++ standard-version gates, integer concepts or traits, and compiler builtins. These headers integrate through `<bit>` and through other libc++ internals that need small constexpr bit primitives.

## Integration Points

Used by internal bit algorithms that want the classic BLSR operation without depending on target-specific intrinsics.

## Risks

The operation assumes unsigned arithmetic; adding signed overloads would introduce overflow hazards.

## Test/Build Signals

Tests should check zero, single-bit values, multi-bit values, and constexpr use for each overload width.
