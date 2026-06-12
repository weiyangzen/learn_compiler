# Research: sources/linux/drivers/gpu/drm/i915/display/intel_drrs.h

## Purpose
`intel_drrs.h` exposes the DRRS control surface to display modeset, frontbuffer, panel, and debugfs integration code.

## Important APIs/data structures
The header declares DRRS capability, state, activation, deactivation, frontbuffer update, CRTC initialization, and debugfs registration functions. It forward-declares `enum drrs_type`, `enum transcoder`, `struct intel_connector`, `struct intel_crtc`, `struct intel_crtc_state`, and `struct intel_display`.

## Control flow
Initialization uses `intel_drrs_crtc_init()` at driver load. Modeset paths use activate/deactivate around CRTC state changes. Frontbuffer tracking reports invalidates and flushes through the exported hooks. Debugfs registration attaches per-CRTC and per-connector files when supported.

## Dependencies
Only Linux integer types are included directly. The implementation pulls in display register and frontbuffer details.

## Integration points
This header links CRTC state, panel capability parsing, and frontbuffer tracking without exposing the internal `crtc->drrs` implementation details.

## Risks
The API assumes callers pass valid CRTC state and frontbuffer bitmasks. Calling activation on joiner secondary or inactive CRTC is filtered in implementation, but misuse can still produce confusing debug output.

## Test/build signals
Build signals are prototype consistency. Runtime signals are DRRS debugfs file creation, correct frontbuffer-triggered refresh changes, and no delayed-work lifetime warnings during CRTC teardown or modeset.
