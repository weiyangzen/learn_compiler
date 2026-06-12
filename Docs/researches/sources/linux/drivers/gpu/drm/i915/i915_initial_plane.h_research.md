# Research: sources/linux/drivers/gpu/drm/i915/i915_initial_plane.h

## Purpose
This header exposes the i915 implementation of the display initial-plane interface.

## Important APIs and Data Structures
It declares `extern const struct intel_display_initial_plane_interface i915_display_initial_plane_interface`. The concrete structure is defined in `i915_initial_plane.c`; the header intentionally avoids including the full display interface definition.

## Control Flow
There is no runtime control flow in this header. It supplies a single symbol for display-parent initialization code to bind against.

## Dependencies
The header depends on the including translation unit already knowing, or only needing a pointer to, `struct intel_display_initial_plane_interface`.

## Integration Points
Display setup code can use this object to call back into i915 for vblank waiting, initial framebuffer object allocation, plane state setup, and cleanup.

## Risks
Because the type is not declared here, include order must provide the interface type before dereferencing the object. Any layout change in the display interface must be reflected by the definition in `i915_initial_plane.c`.

## Test/Build Signals
The main build signal is successful linking of the exported interface symbol and type checking in users that include the proper display-parent interface header.
