# Research: sources/llvm-project/libcxx/include/__bit/endian.h

## Purpose

Defines the C++20 `std::endian` enumeration for compile-time native byte-order inspection.

## Important APIs and Data Structures

Defines `enum class endian` with `little`, `big`, and `native`. Values are derived from libc++ byte-order macros.

## Control Flow

The header selects enum values at preprocessing time and is enabled for C++20 and later.

## Dependencies

Depends on `<__config>` for byte-order configuration macros. Most dependencies are libc++ configuration, C++ standard-version gates, integer concepts or traits, and compiler builtins. These headers integrate through `<bit>` and through other libc++ internals that need small constexpr bit primitives.

## Integration Points

Exposed through `<bit>` and consumed by code that wants portable conditional endian behavior.

## Risks

Correctness depends entirely on platform configuration. Mixed-endian or unsupported targets require careful macro definitions so `native` reflects reality.

## Test/Build Signals

Build tests should validate enum availability in C++20, absence in older modes, and expected values on little- and big-endian targets.
