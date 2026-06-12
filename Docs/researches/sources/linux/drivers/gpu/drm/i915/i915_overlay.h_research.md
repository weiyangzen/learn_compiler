# Research: sources/linux/drivers/gpu/drm/i915/i915_overlay.h

## Purpose
This header exposes the i915 implementation of the display overlay interface.

## Important APIs and Data Structures
It declares `extern const struct intel_display_overlay_interface i915_display_overlay_interface`.

## Control Flow
There is no runtime logic in the header. The function table is defined in `i915_overlay.c`.

## Dependencies
The header relies on users including the display-parent interface type before they dereference the exported object.

## Integration Points
Display initialization code uses this symbol to bind overlay operations to i915-specific GEM, request, and register handling.

## Risks
The declaration must stay consistent with the function table definition. Interface layout changes in display code require matching updates in `i915_overlay.c`.

## Test/Build Signals
Successful linking of the interface symbol and type-checked initialization users is the primary build signal. Runtime behavior is covered by overlay implementation tests.
