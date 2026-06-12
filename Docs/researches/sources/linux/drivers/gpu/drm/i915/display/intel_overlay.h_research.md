# Research: sources/linux/drivers/gpu/drm/i915/display/intel_overlay.h

## Purpose
This header declares the legacy Intel overlay lifecycle and ioctl entry points.

## Important APIs/Data Structures
It forward declares `struct drm_device`, `struct drm_file`, `struct intel_display`, and opaque `struct intel_overlay`. Exposed functions cover setup, availability, cleanup, reset, switch-off, image submission ioctl, and attribute ioctl.

## Control Flow
No local control flow exists. The declarations allow DRM ioctl dispatch and display initialization/cleanup code to call into `intel_overlay.c`.

## Dependencies
Only Linux types are included. Concrete DRM and Intel structures remain opaque to limit header coupling.

## Integration Points
The header is consumed by display initialization, teardown, and ioctl dispatch paths. The opaque overlay pointer is used when switching off an active overlay.

## Risks
Since no stubs are provided, the implementation must be linked for builds that include callers. API users must hold the required modeset locks for direct switch-off calls, as enforced by the implementation.

## Test/Build Signals
Build signals are successful prototype matching for ioctl and lifecycle users. Runtime behavior is in `intel_overlay.c`.
