# Research: sources/linux/drivers/gpu/drm/drm_crtc_internal.h

## Purpose
`drm_crtc_internal.h` is the private cross-file contract for DRM core modesetting internals. It declares object, CRTC, connector, framebuffer, property, atomic, EDID, bridge, debugfs, dumb-buffer, color-management, and panic helper functions used inside the DRM core but not exposed as normal driver API.

## Important APIs/Data Structures
- CRTC declarations include `drm_mode_getcrtc()`, `drm_mode_setcrtc()`, `drm_crtc_check_viewport()`, registration helpers, forced disable, and CRTC fence creation.
- Connector declarations include connector registration, property setting, standard property creation, fwnode lookup, and GETCONNECTOR ioctl handling.
- Mode-object/property declarations cover object ID lifecycle, property enumeration, blob ioctl handling, and reference validation.
- Atomic declarations include atomic ioctl, property access, DPMS commit, disable-plane helper, set-config helper, and debug state printing.
- EDID declarations expose internal extension lookup, override handling, SAD conversion, and firmware loading fallback.

## Control Flow
The header itself has no execution flow. It organizes internal call paths so public ioctl dispatch and DRM device lifecycle code can call into implementation files without exporting those symbols to drivers.

## Dependencies
It includes Linux error/type definitions and forward-declares many DRM types to avoid heavy includes. Conditional sections depend on `CONFIG_DEBUG_FS`, `CONFIG_DRM_LOAD_EDID_FIRMWARE`, and `CONFIG_DRM_PANIC`.

## Integration Points
Nearly every file in this work item touches this header indirectly: `drm_crtc.c` implements CRTC declarations, `drm_connector.c` implements connector declarations, `drm_displayid.c` uses EDID extension lookup, and `drm_debugfs.c` references debug/atomic helpers.

## Risks
Because this is a broad internal hub, signature drift can break many build units. It also makes layering violations easy if implementation-specific helpers are added without clear ownership. Conditional stubs must preserve behavior when optional configs are disabled.

## Test/Build Signals
The strongest signal is a full DRM core build across relevant config combinations: debugfs on/off, panic on/off, EDID firmware loading on/off, atomic and legacy modeset users. Ioctl tests exercise many declarations indirectly through dispatch.
