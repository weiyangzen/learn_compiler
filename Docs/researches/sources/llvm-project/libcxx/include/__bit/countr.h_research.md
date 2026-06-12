# Research: sources/llvm-project/libcxx/include/__bit/countr.h

## Purpose

Implements count-trailing-bit helpers for unsigned integers.

## Important APIs and Data Structures

Defines internal `std::__countr_zero(_Tp)` using `__builtin_ctzg`, public C++20 `countr_zero`, and `countr_one` by counting trailing zeros of the complement.

## Control Flow

The builtin is called with the type digit count as the zero fallback. Public wrappers constrain to unsigned integers and preserve noexcept constexpr behavior.

## Dependencies

Depends on integer traits, `<limits>`, config, and macro hygiene. Most dependencies are libc++ configuration, C++ standard-version gates, integer concepts or traits, and compiler builtins. These headers integrate through `<bit>` and through other libc++ internals that need small constexpr bit primitives.

## Integration Points

Exposed through `<bit>` and available to internals that need trailing-zero counts for bitset or integer algorithms.

## Risks

Zero-input behavior must remain defined. Complement-based `countr_one` requires unsigned input to avoid signed representation issues.

## Test/Build Signals

Tests should cover zero, all-ones, trailing-one positions, `countr_one`, all unsigned widths, and constexpr contexts.
