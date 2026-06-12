# Research: sources/linux/drivers/gpu/drm/hisilicon/kirin/kirin_drm_drv.h

## Purpose
- Defines the shared Kirin DRM object wrappers and backend-driver interface.
- Allows the master driver to stay generic while ADE supplies hardware-specific callbacks and format data.

## Important APIs/Data Structures
- `struct kirin_format` maps DRM fourcc pixel formats to ADE hardware format values.
- `struct kirin_crtc` embeds `struct drm_crtc`, backend hardware context, and enable state.
- `struct kirin_plane` embeds `struct drm_plane`, backend hardware context, and ADE channel number.
- `struct kirin_drm_data` packages supported formats, dimensions, plane counts, DRM driver callbacks, mode-config callbacks, and hardware-context allocation/cleanup hooks.
- `to_kirin_crtc()` and `to_kirin_plane()` recover wrappers from DRM base objects.

## Control Flow
- No executable flow lives here; the master uses `kirin_drm_data` during probe/bind while ADE callbacks use wrapper macros during atomic CRTC/plane operations.

## Dependencies
- Assumes including files have DRM and kernel container macros/types available.
- Externally declares `ade_driver_data`, tying this interface to the ADE backend in this source subset.

## Integration Points
- Included by `kirin_drm_drv.c` and `kirin_drm_ade.c`.
- Defines the boundary between generic Kirin DRM orchestration and ADE hardware programming.

## Risks
- Backend metadata must match the statically embedded plane count in the master driver.
- The generic `void *hw_ctx` interface is flexible but type-unsafe; callbacks must agree on the concrete ADE context type.
- Any callback signature drift in DRM core requires synchronized updates across both master and backend files.

## Test/Build Signals
- Compile success across Kirin master/ADE files is the primary signal.
- Runtime coverage comes from atomic commits invoking the CRTC/plane wrappers and backend data callbacks.
