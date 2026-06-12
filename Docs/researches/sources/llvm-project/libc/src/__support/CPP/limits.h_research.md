# Research: sources/llvm-project/libc/src/__support/CPP/limits.h

## Purpose
Provides a small `numeric_limits` implementation for integral types.

## Important APIs/Data Structures
Defines internal `numeric_limits_impl` and public `cpp::numeric_limits<T>` with integral min/max/digits-like constants derived from signedness and `CHAR_BIT`.

## Control Flow
Compile-time specializations compute bounds from type properties rather than runtime work.

## Dependencies
Depends on limits macros, `is_integral`, `is_signed`, and libc attributes.

## Integration Points
Used by span, math extras, SIMD, and other support code needing numeric bounds without `<limits>`.

## Risks
Scope is narrower than standard `numeric_limits`; unsupported non-integral types have empty behavior.

## Test/Build Signals
CMake target `limits`; compile-time static assertions for signed/unsigned min/max are expected coverage.
