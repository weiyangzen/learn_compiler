# Research: sources/llvm-project/libcxx/include/__cxx03/__chrono/high_resolution_clock.h

## Purpose
`high_resolution_clock.h` defines the C++03 `std::chrono::high_resolution_clock` alias used by libc++.

## Important APIs/Data Structures
The API is a typedef: `high_resolution_clock` aliases `steady_clock` when `_LIBCPP_HAS_MONOTONIC_CLOCK` is enabled, otherwise `system_clock`.

## Control Flow
There is no runtime flow. The preprocessor selects the clock type at compile time based on monotonic-clock availability.

## Dependencies
It depends on `steady_clock`, `system_clock`, and config macros.

## Integration Points
The header is part of `<chrono>` and gives users the highest-resolution clock facade while reusing one of libc++'s concrete clock classes.

## Risks
The alias's steadiness and epoch depend on platform configuration. Code assuming `high_resolution_clock` is always steady is nonportable.

## Test/Build Signals
Build signals include type alias availability. Tests should verify the alias target under monotonic and non-monotonic configurations and that `now()` is available through the alias.
