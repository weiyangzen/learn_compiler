# Research: sources/linux/drivers/gpu/drm/i915/display/g4x_hdmi.h

## Purpose
This header declares the public HDMI initialization and connector atomic-check APIs for G4x-era HDMI support. It also supplies no-op stubs when the i915 implementation is not built.

## Important APIs and Data Structures
- `g4x_hdmi_init(struct intel_display *display, i915_reg_t hdmi_reg, enum port port)` creates and registers a HDMI encoder/connector.
- `g4x_hdmi_connector_atomic_check(struct drm_connector *connector, struct drm_atomic_state *state)` adds G4x-specific atomic validation around HDMI infoframe/audio ownership.
- Forward declarations cover `enum port`, `struct intel_display`, `struct drm_connector`, and `struct drm_atomic_state`.

## Control Flow
- With `I915` defined, callers use the real implementation in `g4x_hdmi.c`.
- Without `I915`, inline stubs return `false` for initialization and `0` for atomic check, making the header safe for reduced builds.

## Dependencies
- Includes `<linux/types.h>` and `i915_reg_defs.h`.
- Depends on DRM connector and atomic-state types by forward declaration rather than including full DRM headers.

## Integration Points
- Display output setup calls `g4x_hdmi_init()` for supported HDMI ports and registers.
- Connector code can use `g4x_hdmi_connector_atomic_check()` as part of atomic validation.
- The header is the contract between HDMI setup code and the platform-specific HDMI implementation.

## Risks
- Stubbed atomic check returns success and performs no G4x infoframe ownership expansion outside i915 builds, so consumers must not expect real behavior there.
- Prototype drift between header and source would break builds with `I915` enabled.
- The non-I915 `port` parameter is typed as `int`, so enum changes should be reviewed with both paths.

## Test and Build Signals
- Compile with `I915` validates linkage to `g4x_hdmi.c`.
- Compile without `I915` validates that stub users do not require the HDMI implementation.
- There are no direct runtime signals in the header.
