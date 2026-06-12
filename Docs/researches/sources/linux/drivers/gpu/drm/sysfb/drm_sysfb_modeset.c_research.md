# Research: sources/linux/drivers/gpu/drm/sysfb/drm_sysfb_modeset.c

## Purpose
This file implements shared DRM/KMS behavior for system framebuffer drivers: fixed display modes, primary-plane format lists, shadow-buffer blitting into firmware memory, CRTC state management, connector mode enumeration, and EDID handling.

## Important APIs/Data Structures
Exported APIs include `drm_sysfb_mode()`, `drm_sysfb_build_fourcc_list()`, plane helper callbacks, plane state reset/duplicate/destroy functions, CRTC helper callbacks and state functions, and `drm_sysfb_connector_helper_get_modes()`. It uses `struct drm_sysfb_device`, `struct drm_sysfb_plane_state`, `struct drm_sysfb_crtc_state`, and `drm_sysfb_blit_func`.

## Control Flow
Mode creation synthesizes a 60 Hz fixed mode and defaults physical dimensions to 96 dpi when absent. Fourcc list construction normalizes alpha formats to non-alpha equivalents and appends emulated XRGB8888 when needed. Plane atomic check enforces no scaling, records the CRTC output format, and reserves conversion memory if source differs from hardware. Begin-access selects a blit helper; update iterates damage clips and copies/converts into scanout memory; disable clears the previous region to black. CRTC checks fixed mode and gamma LUT size. Connector mode helper loads optional one-block EDID but always exposes the fixed firmware mode.

## Dependencies
It depends heavily on DRM atomic helpers, GEM shadow framebuffer helpers, format conversion helpers, damage iteration, EDID helpers, panic scanout buffer definitions, and `iosys_map` address handling.

## Integration Points
Concrete sysfb drivers reuse these callbacks through macros in `drm_sysfb_helper.h`. The helper assumes firmware memory is already mapped in `sysfb->fb_addr` and that fixed format/pitch/mode fields are initialized.

## Risks
Only specific XRGB8888-to-native conversion paths are implemented; unsupported conversions fail during begin access. `atomic_disable()` directly uses `dst.vaddr_iomem`, so mappings backed by system memory would need care if used with that path. EDID extensions are deliberately suppressed, so detailed monitor capabilities are limited.

## Test/Build Signals
Build coverage requires all referenced DRM helper functions. Runtime tests should exercise native and emulated XRGB8888 formats, damage clipping, disable clearing, fixed-mode validation, optional EDID, gamma LUT size checking, and panic scanout buffer reporting.
