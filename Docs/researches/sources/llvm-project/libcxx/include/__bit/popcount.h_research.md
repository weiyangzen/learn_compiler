# Research: sources/llvm-project/libcxx/include/__bit/popcount.h

## Purpose

Implements population-count helpers for unsigned integers.

## Important APIs and Data Structures

Defines internal `std::__popcount(_Tp)` and public C++20 `std::popcount(__unsigned_integer)` using `__builtin_popcountg`.

## Control Flow

The public wrapper simply forwards to the internal builtin-based helper and returns the number of one bits as `int`.

## Dependencies

Depends on integer traits, config, and macro hygiene. Most dependencies are libc++ configuration, C++ standard-version gates, integer concepts or traits, and compiler builtins. These headers integrate through `<bit>` and through other libc++ internals that need small constexpr bit primitives.

## Integration Points

Used by `has_single_bit` and exposed through `<bit>`.

## Risks

Generalized builtin support must cover the unsigned type set; fallback behavior would be needed for compilers without it.

## Test/Build Signals

Tests should cover zero, all ones, alternating bit patterns, every unsigned width, and constexpr evaluation.
