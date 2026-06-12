# Research: sources/linux/drivers/gpu/drm/i915/display/intel_fixed.h

## Purpose
Provides small inline helpers for unsigned 16.16 fixed-point arithmetic used by display code.

## Important APIs/Data Structures
- `uint_fixed_16_16_t` wraps a `u32 val` representing unsigned fixed-point values.
- Constants and helpers include `FP_16_16_MAX`, zero check, conversion to/from `u32`, min/max, clamp from `u64`, division and multiplication with rounding, fixed/fixed multiplication, fixed division, and fixed addition.

## Control Flow
All logic is inline arithmetic. Helpers promote intermediate operations to `u64`, use kernel rounding macros, clamp to `u32`, and warn on overflow or invalid `u32_to_fixed16()` input above `U16_MAX`.

## Dependencies
Uses Linux kernel math, overflow-warning, and integer type headers.

## Integration Points
Included wherever i915 display calculations need compact 16.16 fixed-point values without pulling in heavier DRM fixed-point helpers.

## Risks
The type is unsigned only and stores raw fixed values, so callers must understand scaling. Some helpers return integer results while others return fixed-point values. Overflows warn but still truncate through `clamp_u64_to_fixed16()`.

## Test/Build Signals
Build is header-only. Unit-style coverage would check conversion, rounding, overflow warnings, and expected scaling for multiply/divide/add operations.
