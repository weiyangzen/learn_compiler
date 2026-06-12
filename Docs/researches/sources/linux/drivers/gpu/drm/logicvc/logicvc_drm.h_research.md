# Research: sources/linux/drivers/gpu/drm/logicvc/logicvc_drm.h

## Purpose
Defines the central LogiCVC driver state, display configuration enums, capability descriptors, and container helper.

## Important APIs/Data Structures
Important data structures are `struct logicvc_drm_config`, `struct logicvc_drm_caps`, and `struct logicvc_drm`. The state stores DRM device, reserved memory base, regmap, four clocks, layer list, CRTC, and interface pointers. It also defines display interface and colorspace constants.

## Control Flow
No runtime control flow is implemented. The `logicvc_drm(d)` macro converts from `drm_device` to the containing driver state.

## Dependencies
Depends on Linux regmap/types and DRM device declarations. Forward declares CRTC and interface structs to keep coupling limited.

## Integration Points
Included throughout the LogicVC driver as the shared state contract between probe, CRTC, interface, layer, mode, and OF code.

## Risks
Configuration fields are populated from device tree and then trusted by later components. Missing or inconsistent config can affect plane formats, connector type, and buffer layout.

## Test/Build Signals
Compile-time signal is consistent field usage across all LogicVC objects. Runtime signal is a fully populated `struct logicvc_drm` after probe.
