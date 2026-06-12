# Research: sources/linux/drivers/gpu/drm/i915/i915_panic.h

## Purpose
This header exposes the i915 DRM panic display interface implementation.

## Important APIs and Data Structures
It declares `extern const struct intel_display_panic_interface i915_display_panic_interface`.

## Control Flow
There is no runtime control flow. The implementation lives in `i915_panic.c`.

## Dependencies
The header assumes the consumer has or only needs an opaque declaration of `struct intel_display_panic_interface`.

## Integration Points
Display setup can reference this symbol to use i915 GEM-backed panic scanout operations.

## Risks
The function table definition must remain synchronized with the display panic interface contract.

## Test/Build Signals
Build and link success for display panic users is the key signal. Runtime validation follows `i915_panic.c`.
