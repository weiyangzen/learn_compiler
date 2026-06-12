# Research: sources/linux/drivers/video/fbdev/core/modedb.c

## Purpose
`modedb.c` provides the fbdev standard video-mode database and helpers for parsing user mode strings, trying modes against a framebuffer driver, converting between `fb_var_screeninfo` and `fb_videomode`, comparing modes, and maintaining dynamic modelists.

## Important APIs and Data Structures
The file contains the static `modedb[]` table of standard modes and exports `fb_find_mode()`, `fb_var_to_videomode()`, `fb_videomode_to_var()`, `fb_mode_is_equal()`, `fb_find_best_mode()`, `fb_find_nearest_mode()`, `fb_match_mode()`, `fb_add_videomode()`, `fb_delete_videomode()`, `fb_destroy_modelist()`, `fb_videomode_to_modelist()`, and `fb_find_best_display()`. Dynamic entries use `struct fb_modelist` linked on a `struct list_head`.

## Control Flow
`fb_find_mode()` parses strings such as `<xres>x<yres>[M][R][-bpp][@refresh][i][p][m]` or named modes. It can generate CVT timings through `fb_find_mode_cvt()`, try exact resolution/refresh matches, ignore refresh if needed, fall back to a default mode, and finally try any valid database mode through `fb_try_mode()`. Conversion helpers copy timing fields between var and videomode structures and compute refresh when possible. Modelist helpers add unique modes, delete matching modes, destroy lists, and select best/nearest/preferred modes.

## Dependencies
The file depends on framebuffer core types, kernel list and slab helpers, the CVT generator in `fbcvt.c`, option parsing through `fb_get_options()`, and driver `fb_check_var()` callbacks for final mode acceptance.

## Integration Points
`fbmem.c` registers current modes and prunes modelists with these helpers. `fbcon.c` uses mode matching to track console display state and prevent deletion of active modes. `fbsysfs.c` lists, replaces, and activates modelist entries. `fbmon.c` supplies EDID-derived mode arrays and display specs that feed modelists and best-display selection.

## Risks
Mode parsing is order-sensitive and legacy ABI-compatible, so small parser changes can break boot parameters. `fb_find_mode()` does not clear the caller's `var`, relying on callers to initialize fields they care about. List ownership is manual; added entries allocate with `kmalloc_obj()` and must be destroyed. Best-mode selection can pick a larger mode by geometry before considering refresh, which may surprise callers expecting closest area or exact aspect.

## Test and Build Signals
Build signals include exports resolving for fbdev drivers and sysfs/fbcon users. Runtime signals include correct handling of common boot strings, CVT `M`/`R` options, exact and refresh-ignored matches, fallback return codes 1-4, modelist duplicate suppression, deletion of matching modes, and preferred EDID mode selection through `fb_find_best_display()`.
