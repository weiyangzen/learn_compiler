# Research: sources/linux/drivers/gpu/drm/i915/display/intel_connector.h

## Purpose
`intel_connector.h` declares common connector helper functions used by i915 connector implementations.

## Important APIs/Data Structures
- Allocation/lifetime declarations cover alloc, free, destroy, register, and unregister.
- Attachment/query declarations cover encoder attachment, hardware state, and pipe lookup.
- Mode declarations cover EDID update and DDC mode fetching.
- Property declarations cover audio, broadcast RGB, aspect ratio, HDMI/DP colorspace, and scaling mode attachment.
- Retry work declarations cover queue and cancel functions.

## Control Flow
- Connector-specific files include this header during construction and assign the generic functions into DRM connector callbacks.
- Runtime paths call mode/property helpers as optional feature setup.

## Dependencies
- Includes `<linux/types.h>` for `bool`.
- Forward declares DRM and i915 connector/encoder types plus `struct drm_edid` and `struct i2c_adapter`.
- `enum pipe` is used in a declaration and must be visible to compilation units through included display type headers.

## Integration Points
- Shared across CRT and digital connector implementations.
- Bridges specific encoder files to generic connector lifetime and EDID/property behavior.

## Risks
- Callers must honor the allocation lifecycle documented in the implementation, especially the narrow valid window for `intel_connector_free()`.
- `intel_connector_get_pipe()` requires correct locking even though the header cannot express it.

## Test/Build Signals
- Compile-time failures catch prototype mismatches.
- Runtime coverage comes from connector init/destroy, hotplug retry, DDC probing, and property attachment paths.
