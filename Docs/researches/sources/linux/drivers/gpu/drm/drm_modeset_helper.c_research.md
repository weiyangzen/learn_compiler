# Research: sources/linux/drivers/gpu/drm/drm_modeset_helper.c

## Purpose

This file provides small DRM modeset helper routines that do not fit into more specific helper modules. It reorders panel connectors, fills framebuffer metadata from userspace mode commands, offers a legacy CRTC initializer with a helper-created primary plane, and implements generic atomic suspend/resume helpers for mode configuration.

## Important APIs/Data Structures

- `drm_helper_move_panel_connectors_to_head()` reorders LVDS, eDP, and DSI connectors to the front of the connector list.
- `drm_helper_mode_fill_fb_struct()` initializes `struct drm_framebuffer` metadata from `struct drm_mode_fb_cmd2` and `struct drm_format_info`.
- `drm_crtc_init()` is a legacy wrapper that allocates a default primary plane and calls `drm_crtc_init_with_planes()`.
- `drm_mode_config_helper_suspend()` and `drm_mode_config_helper_resume()` coordinate output polling, DRM clients, atomic suspend/resume state, and stored `mode_config.suspend_state`.
- `safe_modeset_formats` and `primary_plane_funcs` define the minimal default primary plane used by `drm_crtc_init()`.

## Control Flow

- Panel connector reordering builds a temporary list of panel-like connectors while holding `connector_list_lock`, moves matching connector list entries into it, then splices them back at the list head.
- Framebuffer fill simply copies device pointer, format, dimensions, pitches, offsets, modifier, and flags from the validated creation inputs into the framebuffer object.
- Legacy CRTC init allocates a universal primary plane using a minimal XRGB/ARGB format list, marks the plane as `format_default`, then initializes the CRTC with that primary plane and no cursor plane. On failure it cleans up and frees the helper plane.
- Suspend first disables polling when initialized, suspends DRM clients, and calls `drm_atomic_helper_suspend()`. If atomic suspend fails, it resumes clients, reenables polling when appropriate, and returns the error.
- Resume requires an existing stored suspend state, calls `drm_atomic_helper_resume()`, clears the stored state, resumes clients, reenables polling when initialized, and returns the atomic resume result.

## Dependencies

- DRM atomic helper APIs provide the saved atomic state used for suspend and resume.
- DRM client and probe helper APIs suspend/resume fbdev-like clients and output polling.
- DRM plane and framebuffer helpers allocate default planes and fill framebuffer structures.
- DRM fourcc definitions provide the default primary plane formats.
- The helper relies on the mode_config connector list lock and `poll_enabled`/`suspend_state` fields initialized elsewhere.

## Integration Points

- Laptop and panel-oriented drivers can call `drm_helper_move_panel_connectors_to_head()` so userspace sees internal panels before external outputs.
- Driver `fb_create` implementations can use `drm_helper_mode_fill_fb_struct()` after validating a framebuffer creation request and before final object registration.
- Older non-atomic drivers use `drm_crtc_init()` as a compatibility path when they do not provide their own primary plane.
- DRM driver PM callbacks can use `drm_mode_config_helper_suspend()` and `drm_mode_config_helper_resume()` for common atomic KMS suspend/resume sequencing.

## Risks

- `drm_crtc_init()` encodes old hardware assumptions: no primary-plane scaling or repositioning, full-CRTC coverage, no subpixel positioning, and primary always on while the CRTC is enabled.
- Atomic drivers must not rely on the legacy default primary plane helper; they need explicit plane setup.
- Resume returns `-EINVAL` if no suspend state is stored, so PM paths must pair suspend and resume correctly.
- Suspend failure unwinds clients and polling, but any partial side effects from driver atomic suspend still depend on lower helper correctness.
- Connector list reordering manipulates the global connector list directly and must hold the connector list spinlock exactly as implemented.

## Test/Build Signals

- Build coverage comes from exported helper symbols used by DRM drivers.
- Connector ordering tests should verify LVDS, eDP, and DSI connectors move ahead of non-panel connectors while preserving list integrity.
- Framebuffer metadata tests should verify all four pitch and offset slots, modifier index 0, dimensions, flags, and format pointer are copied.
- Legacy CRTC tests should cover allocation failure, `drm_crtc_init_with_planes()` failure cleanup, and successful primary plane defaults.
- PM tests should cover null device no-op behavior, suspend failure unwind, resume without suspend-state warning, and normal polling/client disable/enable ordering.
