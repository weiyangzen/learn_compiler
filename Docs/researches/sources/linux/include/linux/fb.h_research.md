# Research: sources/linux/include/linux/fb.h

## Purpose
This header is the main in-kernel framebuffer interface, defining framebuffer device state, operations, console/display helpers, colormap support, modelist support, deferred I/O, and logging helpers.

## Important APIs/Data Structures
Core structures include `struct fb_info`, `struct fb_ops`, `struct fb_pixmap`, `struct fb_deferred_io`, `struct fb_monspecs`, `struct fb_videomode`, `struct fb_modelist`, `struct fb_blit_caps`, and userspace mirror structs such as `fb_cmap_user`, `fb_image_user`, and `fb_cursor_user`. Important APIs include `register_framebuffer`, `unregister_framebuffer`, `framebuffer_alloc`, `framebuffer_release`, `fb_set_var`, `fb_pan_display`, `fb_blank`, `fb_set_cmap`, mode conversion/search helpers, EDID/DDC helpers, and default sysmem/iomem/dmamem operation macros.

## Control Flow
Drivers allocate and populate `fb_info`, provide `fb_ops`, register the framebuffer, and then the fbdev core routes read/write/mmap/ioctl/pan/blank/cmap requests through those callbacks. Deferred I/O paths queue page-dirty work and call damage callbacks.

## Dependencies
It includes uapi framebuffer definitions plus mutex, printk, refcount, workqueue, and architecture video helpers.

## Integration Points
Framebuffer drivers, fbcon, backlight/LCD devices, device-tree videomode parsing, EDID handling, and userspace fbdev ABI all meet at this header.

## Risks
`fb_info` mixes device lifetime, locks, memory mappings, display state, and console state, so lifetime or locking mistakes can cause UAFs, stale mappings, or console/display corruption. ABI structures and mode flags are compatibility-sensitive.

## Test/Build Signals
Build signals include fbdev drivers and fbcon compiling with selected memory operation helpers. Runtime signals include framebuffer registration, `/dev/fb*` read/write/mmap, mode switching, colormap operations, suspend/resume, EDID parsing, and deferred I/O damage tests.
