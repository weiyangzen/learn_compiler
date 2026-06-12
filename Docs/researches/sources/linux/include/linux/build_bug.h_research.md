# Research: sources/linux/include/linux/build_bug.h

## Purpose
Provides compile-time assertion macros used throughout the kernel to reject impossible or unsupported build configurations and layout assumptions.

## Important APIs/Data Structures
Important macros include `BUILD_BUG_ON_ZERO()`, `BUILD_BUG_ON_NOT_POWER_OF_2()`, `BUILD_BUG_ON_INVALID()`, `BUILD_BUG_ON_MSG()`, `BUILD_BUG_ON()`, `BUILD_BUG()`, `static_assert()`, and `ASSERT_STRUCT_OFFSET()`.

## Control Flow
These macros execute at compile time through compiler assertions, `sizeof` expressions, or `_Static_assert`. They intentionally produce build failures when predicates violate assumptions.

## Dependencies
Includes `linux/compiler.h` for `compiletime_assert()` and related compiler support.

## Integration Points
Used across headers and C files to validate constants, structure layout, power-of-two values, and code paths expected to be optimized away.

## Risks
Conditions must be compile-time evaluable for the intended macro. Misusing `BUILD_BUG_ON()` for runtime conditions can fail unexpectedly or not express the desired validation.

## Test/Build Signals
The signal is compilation itself: valid assumptions build, invalid ones fail with the configured message. Layout-sensitive users should be covered by architecture and configuration matrix builds.
