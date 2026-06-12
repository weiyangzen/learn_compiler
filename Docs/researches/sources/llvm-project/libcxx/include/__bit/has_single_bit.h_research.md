# Research: sources/llvm-project/libcxx/include/__bit/has_single_bit.h

## Purpose

Implements C++20 `std::has_single_bit`, testing whether an unsigned integer is a power of two.

## Important APIs and Data Structures

Defines `has_single_bit(__unsigned_integer)` as `__builtin_popcountg(t) == 1`.

## Control Flow

The function performs a generalized population count and compares it with one, so zero and multi-bit values naturally return false.

## Dependencies

Depends on integer traits, config, and macro hygiene. Most dependencies are libc++ configuration, C++ standard-version gates, integer concepts or traits, and compiler builtins. These headers integrate through `<bit>` and through other libc++ internals that need small constexpr bit primitives.

## Integration Points

Part of `<bit>` and useful to other power-of-two helpers and allocation/alignment code.

## Risks

Builtin availability across unsigned widths is the main dependency; using signed types would be nonconforming and is prevented by the concept.

## Test/Build Signals

Tests should cover zero, one, powers of two, adjacent non-powers, maximum values, all unsigned widths, and constexpr use.
