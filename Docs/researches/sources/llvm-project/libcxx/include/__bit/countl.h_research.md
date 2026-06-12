# Research: sources/llvm-project/libcxx/include/__bit/countl.h

## Purpose

Implements count-leading-bit helpers for unsigned integers.

## Important APIs and Data Structures

Defines internal `std::__countl_zero(_Tp)` using `__builtin_clzg`, public C++20 `countl_zero`, and `countl_one` implemented as leading zero count of the bitwise complement.

## Control Flow

The builtin receives the type's digit count as its zero-input fallback, which gives defined behavior for zero. Public functions simply constrain to unsigned integers and forward.

## Dependencies

Depends on integer traits, `<limits>`, config, and macro push/pop hygiene. Most dependencies are libc++ configuration, C++ standard-version gates, integer concepts or traits, and compiler builtins. These headers integrate through `<bit>` and through other libc++ internals that need small constexpr bit primitives.

## Integration Points

Used by `bit_log2`, `to_chars_integral`, and public `<bit>` APIs.

## Risks

Compiler builtin availability and zero behavior are critical; replacing it with older clz builtins would require explicit zero guards.

## Test/Build Signals

Tests should cover zero, all-ones, leading-one positions, `countl_one`, narrow unsigned types, and constexpr evaluation.
