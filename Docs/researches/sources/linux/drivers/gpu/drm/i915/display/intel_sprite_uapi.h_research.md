# Research: sources/linux/drivers/gpu/drm/i915/display/intel_sprite_uapi.h

## Purpose
Declares the legacy sprite color-key ioctl entry point for use by the i915 DRM ioctl layer.

## Important APIs/Data Structures
- Forward declarations for `struct drm_device` and `struct drm_file`.
- `intel_sprite_set_colorkey_ioctl(struct drm_device *dev, void *data, struct drm_file *file_priv)` accepts a DRM device, ioctl payload, and file-private access context.

## Control Flow
The header has no runtime control flow. It provides the compile-time contract for the implementation in `intel_sprite_uapi.c`.

## Dependencies
- Relies on DRM core types supplied by including translation units.
- The payload is typed as `void *` to match DRM ioctl dispatch conventions; the implementation interprets it as `struct drm_intel_sprite_colorkey`.

## Integration Points
- Included by ioctl registration/dispatch code and by `intel_sprite_uapi.c`.
- Bridges userspace color-key requests to internal `intel_plane_state.ckey` state later consumed by sprite plane programming.

## Risks
- A signature mismatch with DRM ioctl dispatch would be a build-time or link-time failure.
- Because the payload type is opaque at the header boundary, implementation and ioctl table must agree on the UAPI struct size and layout.

## Test/Build Signals
- Build coverage catches missing declarations or changed function signatures.
- Ioctl tests and ABI checks are the main runtime signal that this contract still matches userspace expectations.
