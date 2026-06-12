# Research: sources/linux/drivers/gpu/drm/i915/display/intel_initial_plane.h

## Purpose
Declares entry points for initial primary plane reconstruction and vblank wait.

## Important APIs and Data Structures
Forward-declares `struct intel_crtc` and `struct intel_display`, and exports `intel_initial_plane_config()` and `intel_initial_plane_vblank_wait()`.

## Control Flow
Display initialization calls `intel_initial_plane_config()` after CRTC state is available. Helpers can call `intel_initial_plane_vblank_wait()` when initial plane fixup requires synchronizing with scanout.

## Dependencies
No heavy header dependencies; concrete callback details live in the implementation and parent display interfaces.

## Integration Points
Used by display readout/takeover code and platform-specific initial plane support.

## Risks
The header gives no stub fallback, so users must only call it in builds providing the implementation.

## Test and Build Signals
Build coverage of display initialization and boot handoff paths validates the declarations.
