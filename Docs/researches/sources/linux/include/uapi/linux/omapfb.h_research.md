# Research: sources/linux/include/uapi/linux/omapfb.h

## Purpose
This header defines the framebuffer ioctl ABI for TI OMAP framebuffer devices. It exposes display update, plane setup, VRAM, color key, overlay, sync, and display information operations.

## Important APIs/Data Structures
The `OMAP_IO*` macros encode OMAP framebuffer ioctls. Public commands include mirror, sync, vsync, update mode, capability query, update window, color key, plane setup/query, memory setup/query, wait-for-vsync, memory read, overlay color modes, wait-for-go, VRAM info, tear sync, and display info. Structs include `omapfb_update_window`, `omapfb_plane_info`, `omapfb_mem_info`, `omapfb_caps`, `omapfb_color_key`, `omapfb_memory_read`, `omapfb_ovl_colormode`, `omapfb_vram_info`, `omapfb_tearsync_info`, and `omapfb_display_info`.

## Control Flow
Userspace uses framebuffer device ioctls to query capabilities, configure planes and memory, set manual or automatic update mode, then request window updates or wait for display synchronization. Color key and overlay mode commands configure compositing behavior. Memory read copies a rectangular region into a user-provided buffer.

## Dependencies
The header includes `<linux/fb.h>`, `<linux/ioctl.h>`, and `<linux/types.h>`. `struct omapfb_ovl_colormode` embeds `struct fb_bitfield`, and `omapfb_memory_read` includes a userspace pointer and `size_t`.

## Integration Points
This ABI integrates with legacy framebuffer applications and OMAP display drivers, especially systems that predate or coexist with DRM/KMS. It bridges userspace UI/update code and OMAP-specific display controller capabilities.

## Risks
Several ioctls use `_IOW` even for query-like operations, so callers must follow the defined command rather than infer direction from names. Structures contain reserved fields that should be zeroed for forward compatibility. Manual update and tear-sync behavior depends on display capability flags. Pointer and `size_t` fields need compatibility handling.

## Test/Build Signals
Build signals include inclusion with framebuffer headers and correct ioctl definitions. Runtime tests should query caps, set and get update modes, validate reserved-zero behavior, exercise window update bounds, and confirm vsync/wait commands behave on supported hardware.
