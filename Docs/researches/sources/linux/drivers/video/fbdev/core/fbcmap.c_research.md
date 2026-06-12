# Research: sources/linux/drivers/video/fbdev/core/fbcmap.c

## Purpose
This file implements fbdev color-map allocation, copying, user transfer, default maps, setting, and inversion. It provides shared cmap support for pseudocolor and directcolor framebuffer drivers.

## Important APIs and Data Structures
Exported APIs include `fb_alloc_cmap_gfp()`, `fb_alloc_cmap()`, `fb_dealloc_cmap()`, `fb_copy_cmap()`, `fb_cmap_to_user()`, `fb_set_cmap()`, `fb_set_user_cmap()`, `fb_default_cmap()`, and `fb_invert_cmaps()`. Static default maps define 2-, 4-, 8-, and 16-color red/green/blue arrays.

## Control Flow
Allocation sizes red/green/blue and optional transparency arrays, preserving existing maps when possible. Copy helpers transfer cmap channels between kernel maps or to/from userspace. `fb_set_cmap()` iterates requested entries, calls the driver's `fb_setcolreg()` when present, and updates `info->cmap`. `fb_default_cmap()` chooses the smallest built-in map covering the requested size, and `fb_invert_cmaps()` swaps black/white defaults.

## Dependencies
It depends on fbdev cmap structures, memory allocation, user-copy APIs, driver `fb_setcolreg()` implementations, and fixed default color tables.

## Integration Points
Drivers allocate `info->cmap` during probe/init and deallocate it during remove/error paths. `fb_chrdev.c` uses `fb_set_user_cmap()` and `fb_cmap_to_user()` for `FBIOPUTCMAP` and `FBIOGETCMAP` ioctls.

## Risks
Color-map length and start offsets must be validated to avoid out-of-range updates. Partial allocation or copy failures require cleanup. Drivers without `fb_setcolreg()` can store cmap state but cannot program hardware. Inverting default maps is global state and affects later defaults.

## Test and Build Signals
Build signals include `fbcmap.o` in the core fb object and exported cmap symbols resolving for drivers. Runtime signals include successful cmap allocation/free, correct `FBIOGETCMAP`/`FBIOPUTCMAP`, hardware palette updates through `fb_setcolreg()`, default map selection by length, and no leaks on allocation failures.
