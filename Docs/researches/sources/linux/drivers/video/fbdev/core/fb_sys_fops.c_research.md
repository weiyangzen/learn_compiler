# Research: sources/linux/drivers/video/fbdev/core/fb_sys_fops.c

## Purpose
This file provides generic fbdev read and write helpers for framebuffers backed by normal system memory. It is the RAM-backed counterpart to `fb_io_fops.c`.

## Important APIs and Data Structures
The exported APIs are `fb_sys_read()` and `fb_sys_write()`. They use `struct fb_info` fields `screen_buffer`, `screen_size`, `fix.smem_len`, `flags`, and optional `fbops->fb_sync`.

## Control Flow
Read validates that `screen_buffer` is present, derives total size, clamps offset/count, synchronizes if requested, copies directly from framebuffer RAM to userspace, advances the file position, and returns bytes copied or an error. Write mirrors that flow with bounds checks for `-EFBIG`/`-ENOSPC`, copies from userspace into RAM, advances the position, and returns partial progress when applicable.

## Dependencies
It depends on fbdev core types, user-copy helpers, module/export infrastructure, and the convention that RAM-backed helpers are used with `FBINFO_VIRTFB`.

## Integration Points
RAM-backed fbdev drivers select `CONFIG_FB_SYSMEM_FOPS` or helper bundles and install these functions through default system-memory `fb_ops` macros. `/dev/fb*` file operations dispatch to them through `fb_chrdev.c`.

## Risks
Using this helper on I/O-memory framebuffers only warns and can access invalid memory. Direct CPU copies assume the framebuffer RAM mapping is coherent enough for the driver; drivers with shadow buffers or deferred flush requirements must combine this with appropriate sync/deferred-I/O behavior.

## Test and Build Signals
Build coverage requires `CONFIG_FB_SYSMEM_FOPS`. Runtime signals include correct read/write bounds behavior, partial-copy error handling, warning on non-virtual framebuffers, sync hook invocation, and visible updates for RAM-backed framebuffers.
