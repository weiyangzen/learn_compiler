# Research: sources/linux/drivers/gpu/drm/clients/drm_fbdev_client.c

## Purpose

This file implements the DRM in-kernel client that provides legacy fbdev emulation on top of a DRM modesetting device. It connects the generic DRM client lifecycle to `drm_fb_helper` setup, hotplug probing, suspend/resume, restore, and teardown.

## Important APIs/Data Structures

The main exported-internal entry point is `drm_fbdev_client_setup()`. The central data structure is `struct drm_fb_helper`, reached from `struct drm_client_dev` through `drm_fb_helper_from_client()`. The file defines a `struct drm_client_funcs` table with `free`, `unregister`, `restore`, `hotplug`, `suspend`, and `resume` callbacks.

Important helper calls include `drm_fb_helper_prepare()`, `drm_client_init()`, `drm_client_register()`, `drm_fb_helper_init()`, `drm_fb_helper_initial_config()`, `drm_fb_helper_hotplug_event()`, `drm_fb_helper_unregister_info()`, `drm_fb_helper_fini()`, and `drm_fb_helper_set_suspend_unlocked()`.

## Control Flow

Setup derives a fbdev color mode from the preferred `struct drm_format_info` when supplied, otherwise from `dev->mode_config.preferred_depth`. It warns if the DRM device is not registered or already has a fb helper, allocates and prepares a `drm_fb_helper`, initializes a DRM client named `fbdev`, then registers that client.

Hotplug is the deferred probing path. If the device already has `dev->fb_helper`, the event is forwarded. Otherwise the helper is initialized, legacy modeset drivers disable unused functions, and initial fbdev configuration is attempted. On failure the helper is finalized and an error is logged.

## Dependencies

The implementation depends on DRM client infrastructure, CRTC helper behavior, fb helper APIs, FourCC format metadata, and driver modeset capability. It is compiled only when `CONFIG_DRM_FBDEV_EMULATION` adds it to `drm_client_lib.o`.

## Integration Points

`drm_client_setup.c` calls `drm_fbdev_client_setup()` when the selected client is `fbdev`. DRM device unregister invokes client unregister/free paths. Suspend/resume users are expected to call DRM client suspend/resume helpers directly or via `drm_mode_config_helper_suspend()`.

## Risks

The color-mode conversion still carries a TODO to use format information throughout DRM, so unusual formats can be reduced to legacy bpp/depth behavior. Partial initialization requires careful unregister handling because a framebuffer device may or may not exist. Hotplug setup can fail late if connector probing or framebuffer allocation fails.

## Test/Build Signals

Build coverage comes from enabling `CONFIG_DRM_FBDEV_EMULATION`. Runtime signals include successful creation of a fbdev device, fbcon binding on top of DRM, hotplug-triggered retry when no connectors existed at initial setup, and logged `fbdev: Failed to setup emulation` messages on error paths.
