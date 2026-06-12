# Research: sources/linux/drivers/gpu/drm/sysfb/drm_sysfb_helper.h

## Purpose
This header defines the shared helper API and state containers used by DRM system framebuffer drivers.

## Important APIs/Data Structures
Key structures include `struct drm_sysfb_device`, `struct drm_sysfb_plane_state`, and `struct drm_sysfb_crtc_state`. It declares format parsing helpers, screen_info helpers, fixed mode construction, plane helper functions, state reset/duplicate/destroy functions, CRTC helpers, connector helpers, and mode-config macros.

## Control Flow
The header provides macros that concrete drivers embed into their DRM plane, CRTC, connector, and mode-config function tables. Inline converters map DRM base objects back to sysfb-specific containers.

## Dependencies
It depends on DRM device, CRTC, GEM atomic helper, modes, iosys-map, and pixel-format definitions. Screen-info declarations are conditional on `CONFIG_SCREEN_INFO`.

## Integration Points
Every concrete sysfb driver includes this header to share fixed-mode, shadow-plane, blit, connector, and framebuffer creation behavior. It also defines the native-plus-emulated fourcc list size and linear modifier list used by primary planes.

## Risks
The helper macros hide substantial behavior, so concrete drivers must initialize `drm_sysfb_device` fields before calling DRM mode setup. `fb_addr`, `fb_format`, `fb_pitch`, and `fb_mode` are assumed valid by shared plane and CRTC helpers.

## Test/Build Signals
Compilation of all sysfb drivers validates table macros and conditional declarations. Runtime tests should confirm that each driver initializes the shared struct sufficiently before plane updates and connector mode enumeration.
