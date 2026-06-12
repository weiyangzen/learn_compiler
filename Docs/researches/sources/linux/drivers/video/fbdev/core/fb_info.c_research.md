# Research: sources/linux/drivers/video/fbdev/core/fb_info.c

## Purpose
This file allocates and releases `struct fb_info` instances for framebuffer drivers. It centralizes allocation sizing, private data placement, locking initialization, and optional backlight curve state initialization.

## Important APIs and Data Structures
The exported APIs are `framebuffer_alloc(size_t size, struct device *dev)` and `framebuffer_release(struct fb_info *info)`. `framebuffer_alloc()` allocates one block containing `struct fb_info`, padding, and optional driver-private storage referenced by `info->par`.

## Control Flow
Allocation computes alignment padding after `struct fb_info`, allocates zeroed memory, initializes `info->device`, `info->par`, locks and mutexes, aperture list, pixmap lock, modelist, and optional backlight curve mutex/default curve. Release destroys optional backlight state, removes aperture bookkeeping, and frees the allocation.

## Dependencies
It depends on fbdev core structures, kernel allocation APIs, mutex/list initialization, aperture tracking fields, and optional `CONFIG_FB_BACKLIGHT` support.

## Integration Points
All fbdev drivers in this work item allocate their `fb_info` through `framebuffer_alloc()` and release it through `framebuffer_release()`. The returned object is later passed to `register_framebuffer()` and populated with driver `fb_ops`.

## Risks
Drivers must not separately free `info->par` because it may be embedded in the same allocation. Release must only occur after unregistering the framebuffer and freeing driver-owned resources. Incorrect size or alignment handling would break private data placement for many drivers.

## Test and Build Signals
Build signals include exported `framebuffer_alloc` and `framebuffer_release` resolving for drivers. Runtime signals include zero-initialized `fb_info`, valid private data pointer when size is nonzero, initialized locks/lists, and leak-free release after failed probe and normal remove paths.
