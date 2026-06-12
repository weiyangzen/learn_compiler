# Research: sources/linux/include/drm/drm_fb_helper.h

## Purpose
`drm_fb_helper.h` defines the fbdev emulation helper interface layered on top of DRM KMS. It provides structures and operations for exposing a legacy `fb_info` while using DRM framebuffers and clients internally.

## Important APIs/Data Structures
`struct drm_fb_helper_surface_size` describes fbdev size and backing scanout surface dimensions/depth. `struct drm_fb_helper_funcs` provides optional dirty, restore, and suspend callbacks. `struct drm_fb_helper` embeds a DRM client, client buffer, framebuffer, device, callbacks, `fb_info`, pseudo palette, damage tracking, work items, lock, hotplug/deferred setup state, preferred bpp, and optional deferred I/O state. APIs include prepare/unprepare/init/fini, fb_ops defaults, blank/pan/set_par/check_var, restore, unregister, fill_info, damage range/area, deferred I/O, suspend, cmap/ioctl, hotplug, initial config, and `drm_fb_helper_gem_is_fb()`.

## Control Flow
Drivers prepare and initialize a fb helper, then initial configuration allocates a framebuffer and fills a `fb_info`. fbdev writes mark damage, which is flushed through work and optional `fb_dirty`. Hotplug can trigger reprobe or deferred setup if no outputs are connected. Suspend/resume paths call helper suspend operations.

## Dependencies
The header includes `linux/fb.h` and `drm_client.h`, with forward declarations for clip rects and helper types. Many APIs are compiled only when `CONFIG_DRM_FBDEV_EMULATION` is enabled; otherwise only minimal stubs remain.

## Integration Points
It integrates with `drm_device.fb_helper`, `drm_driver.fbdev_probe`, generic DRM clients, framebuffer allocation helpers, fb_ops, deferred I/O, console handoff, and hotplug handling.

## Risks
fbdev emulation has complex locking around `lock`, damage lock, console interactions, and KMS locks. Deferred setup/hotplug state can miss reprobes if not handled consistently. Optional i915-only callbacks are not intended for new drivers. Behavior changes under `CONFIG_DRM_FBDEV_EMULATION`.

## Test/Build Signals
Build with fbdev emulation enabled and disabled. Runtime tests include console framebuffer creation, damage flushing, hotplug reprobe, suspend/resume, cmap/ioctl operations, deferred I/O, and GEM object identification for the fbdev framebuffer.
