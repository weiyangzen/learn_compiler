# Research: sources/linux/drivers/gpu/drm/i915/display/intel_modeset_setup.h

## Purpose
This header exposes the modeset hardware-state setup entry point to the rest of the i915 display driver.

## Important APIs/Data Structures
It forward declares `struct drm_modeset_acquire_ctx` and `struct intel_display`, then declares `intel_modeset_setup_hw_state(struct intel_display *display, struct drm_modeset_acquire_ctx *ctx)`.

## Control Flow
There is no executable control flow in the header. Including code can call the setup routine after display objects exist and while modeset locking is coordinated through the supplied acquire context.

## Dependencies
The header intentionally avoids including DRM or Intel display headers directly. It relies on forward declarations to keep compile dependencies small.

## Integration Points
The declaration bridges display initialization/resume code to `intel_modeset_setup.c`. The acquire context parameter ties the setup path into DRM modeset lock acquisition and deadlock handling.

## Risks
The main risk is API misuse: callers must pass a valid `intel_display` with initialized DRM mode objects and an acquire context suitable for noatomic cleanup paths. The header itself has no conditional stubs, so the implementation must be linked where declared.

## Test/Build Signals
Build signals are include-guard correctness and successful linkage to `intel_modeset_setup_hw_state()`. Runtime behavior is covered by the `.c` file.
