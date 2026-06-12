# Research: sources/linux/drivers/gpu/drm/i915/display/intel_frontbuffer.h

## Purpose
Defines frontbuffer tracking types, bit layout, operation origins, inline invalidate/flush helpers, and exported tracking functions.

## Important APIs/Data Structures
- `enum fb_op_origin` identifies CPU, command-stream, flip, dirtyfb, and cursor-update origins.
- `struct intel_frontbuffer` stores display pointer, atomic tracking bits, and flush work.
- Macros define eight frontbuffer bits per pipe, plane bit calculation, overlay bit, and per-pipe masks.
- Inline `intel_frontbuffer_invalidate()` and `intel_frontbuffer_flush()` avoid calls when there is no tracked frontbuffer or no bits.

## Control Flow
Inline helpers read the atomic bitmask and call the out-of-line implementation only when necessary. The header defines how callers express frontbuffer ownership with `intel_frontbuffer_track()` and how they send lifecycle notifications.

## Dependencies
Uses Linux atomic, bits, and workqueue type headers plus forward declarations for DRM and display objects.

## Integration Points
Included by fbdev, framebuffer/GEM tracking, plane update code, and feature modules such as FBC that consume origin types.

## Risks
The bit allocation is constrained by `atomic_t` size and `I915_MAX_PLANES/PIPES`; implementation build bugs enforce this. A wrong origin value changes how FBC/PSR/DRRS treat the event.

## Test/Build Signals
Build catches bit-layout constraints through `BUILD_BUG_ON()` in the implementation. Runtime validation follows invalidate/flush/flip behavior and warnings when tracked bits are unbalanced.
