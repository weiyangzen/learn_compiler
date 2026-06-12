# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/omapfb-ioctl.c

## Purpose
This file implements the OMAP framebuffer ioctl dispatcher and helper routines. It translates userspace fbdev/OMAPFB ioctl requests into overlay setup, framebuffer memory management, display updates, update-mode control, color keying, vsync/GO waits, display tests, memory reads, tear-sync toggles, and display information queries.

## Important APIs/data structures
The main public API is `omapfb_ioctl()`, with exported helpers `omapfb_set_update_mode()` and `omapfb_get_update_mode()`. Internal helpers include `get_mem_idx()`, `get_mem_region()`, `omapfb_setup_plane()`, `omapfb_query_plane()`, `omapfb_setup_mem()`, `omapfb_query_mem()`, `omapfb_update_window()`, color-key helpers, `omapfb_memory_read()`, `omapfb_get_ovl_colormode()`, and `omapfb_wait_for_go()`. The ioctl argument union covers OMAPFB update windows, plane/memory info, caps, color keys, overlay color modes, update mode, memory read, VRAM info, tearsync info, display info, and CRT index.

## Control flow
`omapfb_ioctl()` zeroes a local union, switches on `cmd`, copies arguments from userspace when needed, calls the matching helper or display/overlay/manager callback, and copies results back. Plane setup locks old/new memory regions in id order, optionally switches framebuffer region, disables or configures the first overlay, applies the manager, enables the overlay if requested, and rolls back overlay info/region on failure. Memory setup syncs the display, locks the memory region, rejects mapped or enabled users, and reallocates framebuffer memory. Update-window validates display bounds before calling the display update callback. Vsync finds the manager from the display chain and calls `wait_for_vsync()`.

## Dependencies
The file depends on fbdev types, Linux uaccess/vmalloc/mm helpers, `linux/omapfb.h`, `video/omapfb_dss.h`, `video/omapvrfb.h`, and local `omapfb.h`. It calls OMAPFB memory helpers, overlay callbacks, display driver callbacks, manager lookup, and DSS color-mode conversion.

## Integration points
This is the userspace control surface for the OMAP fbdev driver. It bridges `/dev/fb*` ioctl calls to DSS overlays/managers/displays created by the OMAP DSS stack. It also integrates with manual-update displays, tear elimination, memory-read-capable displays, and legacy VRAM-info expectations.

## Risks
Many ioctls assume `ofbi->overlays[0]` as the plane target, so multi-overlay behavior is limited. Plane setup rollback restores overlay info and memory region but cannot undo every side effect if manager apply or enable partially changed hardware. Memory reallocation is rejected while mapped or enabled, but depends on correct region lock/map counts. `OMAPFB_GET_VRAM_INFO` returns fixed fake 64 MiB values for compatibility. `omapfb_memory_read()` bounds width/height but relies on multiplication fitting and display driver correctness.

## Test/build signals
Build requires all ioctl constants and OMAPFB/DSS helper declarations. Runtime signals include successful `OMAPFB_SETUP_PLANE`/`QUERY_PLANE`, memory resize rejection while mapped/enabled, manual/auto update mode changes, update-window bounds checking, color-key apply through manager info, `FBIO_WAITFORVSYNC`, `OMAPFB_WAITFORGO`, memory-read copying to userspace, tear-sync toggling, and display-info reads. Unknown ioctls log the command and return `-EINVAL`; user copy failures return `-EFAULT`.
