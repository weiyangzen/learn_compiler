# Research: sources/llvm-project/libcxx/include/__chrono/high_resolution_clock.h

## Purpose

Defines `chrono::high_resolution_clock` as an alias to the best available libc++ clock.

## Important APIs and Data Structures

Typedefs `high_resolution_clock` to `steady_clock` when `_LIBCPP_HAS_MONOTONIC_CLOCK` is true, otherwise to `system_clock`.

## Control Flow

Selection is entirely compile-time through configuration macros.

## Dependencies

Depends on steady_clock, system_clock, and config.

## Integration Points

Provides the standard high-resolution clock name used by public `<chrono>`.

## Risks

Alias choice affects `is_steady`, duration, and semantics visible to user code. Platform configuration must reflect whether monotonic clock support is present.

## Test/Build Signals

Build tests should check alias availability and expected `is_steady`/type identity under monotonic and non-monotonic configurations.
