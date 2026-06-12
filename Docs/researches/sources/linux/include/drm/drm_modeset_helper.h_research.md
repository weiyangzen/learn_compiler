# Research: sources/linux/include/drm/drm_modeset_helper.h

## Purpose
`drm_modeset_helper.h` declares small, central KMS helper entry points for panel connector ordering, framebuffer metadata filling, legacy CRTC initialization, and mode-config suspend/resume.

## Important APIs/Data Structures
- `drm_helper_move_panel_connectors_to_head()` reorders panel connectors ahead of others.
- `drm_helper_mode_fill_fb_struct()` fills a framebuffer from format info and an ADD_FB2-style command.
- `drm_crtc_init()` initializes a CRTC with a function table.
- `drm_mode_config_helper_suspend()` and `drm_mode_config_helper_resume()` save and restore atomic mode config state around system suspend.

## Control Flow
Drivers use these helpers during KMS setup and power management. Framebuffer creation callbacks validate/resolve backing objects, then call `drm_helper_mode_fill_fb_struct()` before framebuffer registration. Suspend helpers capture the active modeset state into `mode_config.suspend_state`; resume restores it.

## Dependencies
The header forward-declares CRTC, CRTC funcs, device, format info, framebuffer, and framebuffer command types. It relies on definitions from core DRM KMS headers in including translation units.

## Integration Points
It connects `drm_mode_config_funcs.fb_create()` implementations to framebuffer metadata setup, CRTC initialization to core KMS object registration, and `drm_mode_config` suspend state to helper power-management flows.

## Risks
Framebuffer filling does not replace driver validation of backing storage, modifiers, pitches, and offsets. Suspend/resume helpers assume a working atomic modeset path and must be paired correctly. `drm_crtc_init()` is a lower-level/legacy-style initializer compared with newer managed patterns.

## Test/Build Signals
Tests should cover framebuffer metadata propagation from `drm_mode_fb_cmd2`, connector ordering side effects, CRTC init registration, and suspend/resume state capture and restoration. Build requires the corresponding helper implementation objects.
