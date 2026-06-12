# Research: sources/linux/drivers/gpu/drm/clients/drm_log.c

## Purpose

This file implements a simple DRM boot logger client that renders kernel messages directly onto DRM scanout buffers until userspace takes over. It is intended for debugging and for systems that want visible boot logs without a full fbdev console.

## Important APIs/Data Structures

The core structures are `struct drm_log`, which owns a `struct drm_client_dev`, `struct console`, lock, probe state, and scanout array, and `struct drm_log_scanout`, which tracks a client buffer, font, dimensions, current line, pixel format, and colors.

Important functions include `drm_log_register()`, `drm_log_init_client()`, `drm_log_setup_modeset()`, `drm_log_write_thread()`, `drm_log_draw_kmsg_record()`, and the `drm_log_client_funcs` callbacks. Rendering uses DRM draw helpers such as `drm_draw_blit16()`, `drm_draw_blit24()`, `drm_draw_blit32()`, `drm_draw_get_char_bitmap()`, `drm_draw_color_from_xrgb8888()`, and `drm_draw_can_convert_from_xrgb8888()`.

## Control Flow

Registration allocates a `drm_log`, initializes a DRM client named `drm_log`, registers it, and registers an nbcon console named `drm_log`. The first console write lazily probes modesets, creates dumb buffers for usable CRTCs, commits them, and then draws log records line by line.

Each write path acquires the console device lock, checks internal DRM master ownership, maps each scanout buffer locally, blits font glyphs with a separate color for printk timestamps, advances the circular line index, flushes the modified rectangle, and unmaps. Hotplug frees scanout buffers and marks the client for reprobe.

## Dependencies

The code depends on DRM client modeset helpers, DRM dumb client buffers, DRM draw internals, Linux console nbcon callbacks, font support, `iosys_map`, and kernel printk record formatting conventions. It is compiled under `CONFIG_DRM_CLIENT_LOG`, which selects the required draw and font dependencies.

## Integration Points

`drm_client_setup.c` calls `drm_log_register()` when the selected client is `log`. The Linux console subsystem calls `write_thread`, `device_lock`, and `device_unlock`. DRM client lifecycle callbacks handle restore, hotplug, suspend, resume, unregister, and free.

## Risks

The logger assumes supported scanout formats can be converted from XRGB8888 and that a default font exists for the mode dimensions. It depends on printk timestamp formatting for prefix coloring. Hotplug and console write paths share scanout state, so lock ordering and delayed reprobe behavior are important. This is debugging-oriented code, not a full terminal.

## Test/Build Signals

Build signals require `CONFIG_DRM_CLIENT_LOG`, `DRM_DRAW`, and `FONT_SUPPORT`. Runtime signals include a registered `drm_log` console, visible printk output on connected displays, successful reprobe after hotplug, and lack of scanout allocation warnings such as `drm_log can't create framebuffer`.
