# Research: sources/linux/drivers/gpu/drm/drm_fb_helper.c

## Purpose
This file implements the generic DRM fbdev emulation helper. It bridges legacy `fb_info` operations onto DRM client modesets, framebuffer allocation callbacks, hotplug reprobe, damage flushing, suspend/resume, colormap updates, panning, and initial console framebuffer registration.

## Important APIs/Data Structures
- Module parameters `fbdev_emulation`, `drm_fbdev_overalloc`, and optional `drm_leak_fbdev_smem` control whether fbdev emulation runs, the overallocated virtual height, and whether physical framebuffer addresses are exposed.
- Lifecycle APIs include `drm_fb_helper_prepare()`, `drm_fb_helper_init()`, `drm_fb_helper_initial_config()`, `drm_fb_helper_unregister_info()`, `drm_fb_helper_fini()`, and `drm_fb_helper_unprepare()`.
- fbdev operation helpers include `drm_fb_helper_blank()`, `drm_fb_helper_setcmap()`, `drm_fb_helper_ioctl()`, `drm_fb_helper_check_var()`, `drm_fb_helper_set_par()`, and `drm_fb_helper_pan_display()`.
- Damage and suspend APIs include `drm_fb_helper_damage_range()`, `drm_fb_helper_damage_area()`, `drm_fb_helper_deferred_io()`, `drm_fb_helper_set_suspend()`, and `drm_fb_helper_set_suspend_unlocked()`.
- Core structures are `struct drm_fb_helper`, `struct drm_client_dev`, `struct drm_mode_set`, `struct drm_fb_helper_surface_size`, `struct fb_info`, `struct fb_var_screeninfo`, and `struct drm_clip_rect`.

## Control Flow
`drm_fb_helper_prepare()` initializes locks, work items, damage state, preferred bpp, and helper callbacks. `drm_fb_helper_init()` attaches the helper to `dev->fb_helper`. `drm_fb_helper_initial_config()` probes connectors through DRM client modeset helpers, allocates `fb_info`, calls the driver's `fbdev_probe` callback to allocate the backing framebuffer, assigns the framebuffer to client modesets, fills physical size and rotation hints, and registers the framebuffer with fbdev core.

Runtime fbdev operations serialize through `fb_helper->lock` and DRM master acquisition where needed. Blank maps fbdev blanking states to DPMS, set-par restores the fbdev DRM client modeset, pan updates client mode-set offsets then commits, and setcmap either updates the pseudo palette or programs legacy/atomic gamma state.

Damage collection converts write ranges or areas into a bounding clip under `damage_lock`, schedules `damage_work`, waits for vblank, clears the accumulated clip, and calls the backend-specific `fb_dirty` hook. On dirty failure, the clip is merged back so later work can retry.

Hotplug handling either completes deferred setup, delays while a DRM master or framebuffer is unavailable, or reprobes client modesets, reassigns fbdev framebuffer state, and calls `drm_fb_helper_set_par()`.

## Dependencies
The implementation depends on Linux fbdev core, console locking, workqueues, DRM client modeset helpers, atomic state for gamma LUT updates, DRM master internals, connector iteration, format helpers, and fb deferred-I/O when configured. Backend files such as DMA, SHMEM, and TTM fbdev helpers supply the driver `fbdev_probe` implementations and `fb_dirty` callbacks.

## Integration Points
DRM drivers call this through fbdev emulation setup, either directly or through memory-manager-specific helpers. `dev->driver->fbdev_probe` is the key backend integration point: it creates a `drm_client_buffer`, framebuffer, `fb_info`, and fb_ops. The helper also integrates with hotplug polling, suspend/resume helpers, framebuffer dirty callbacks, gamma/color management properties, `FBIO_WAITFORVSYNC`, and fbcon rotation hints.

## Risks
The code crosses fbdev, console, DRM master, modeset, and workqueue locking domains; ordering mistakes can deadlock or cause display stealing from userspace masters. Damage work is skipped during oops/panic to avoid blocked workqueue locks. Deferred setup and delayed hotplug flags are subtle because hotplug may arrive before initial registration. The `drm_leak_fbdev_smem` behavior intentionally preserves unsafe legacy ABI. Pixel format changes are largely rejected, so userspace expecting fbdev mode changes can fail.

## Test/Build Signals
Build signals include `CONFIG_DRM_KMS_HELPER`, `CONFIG_FB`, and backend fbdev emulation helpers. Runtime signals include successful `/dev/fb*` registration, fbcon display after initial config, correct hotplug reprobe, working `FBIO_WAITFORVSYNC`, panning within virtual dimensions, damage callbacks after mmap or fbops writes, and clean suspend/resume without pending damage work timeouts.
