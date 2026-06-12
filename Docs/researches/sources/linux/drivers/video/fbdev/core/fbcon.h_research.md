# Research: sources/linux/drivers/video/fbdev/core/fbcon.h

## Purpose
`fbcon.h` is the private interface shared by fbcon core code and fbcon low-level rendering backends. It defines the per-console display snapshot, per-framebuffer console state, the bitops dispatch table, attribute decoding helpers, scroll-mode constants, and rotation-aware dimension helper macros.

## Important APIs and Data Structures
`struct fbcon_display` caches console-visible mode fields, font data, scroll state, geometry, rotation, and the matched `fb_videomode`. `struct fbcon_bitops` is the drawing vtable for block moves, clears, text blits, margin clears, cursor drawing, pan-start update, and optional font rotation. `struct fbcon_par` is attached to `fb_info->fbcon_par` and tracks cursor work/state, current VC, blink settings, blanking/graphics state, rotation cache, temporary cursor buffers, and selected `bitops`. Important helpers include `fb_scrollmode()`, `real_y()`, `get_attribute()`, `mono_col()`, and `FBCON_SWAP()`.

## Control Flow
The header does not execute standalone control flow. It structures the control path used by `fbcon.c`: initialize `fbcon_par`, choose a `fbcon_bitops` implementation, decode VC attributes for monochrome framebuffers, translate virtual scrolled row numbers with `real_y()`, and swap x/y extents when a rotated backend is active.

## Dependencies
It depends on Linux font, VT, framebuffer, workqueue, and I/O types. It declares hooks provided by fbcon core, software cursor code, tile blitting code when enabled, and rotation-specific implementations when `CONFIG_FRAMEBUFFER_CONSOLE_ROTATION` is enabled.

## Integration Points
`fbcon.c` owns allocation and high-level use of `struct fbcon_par` and `struct fbcon_display`. `fbcon_cw.c`, `fbcon_ccw.c`, `fbcon_ud.c`, and unrotated/tile backends install `struct fbcon_bitops`. `softcursor.c` uses `fbcon_par` cursor buffers. `fbmem.c` provides helpers such as `fb_get_color_depth()` used indirectly by `get_attribute()`.

## Risks
The structures are shared across many rendering backends, so field lifetime and ownership are implicit. `fb_scrollmode()` compiles to fixed redraw behavior when legacy acceleration is disabled, changing runtime behavior without changing callers. `get_attribute()` only marks underline/reverse/bold for depth-1 visuals; other visuals rely on color handling elsewhere. Rotation helpers depend on consistent `FB_ROTATE_*` values and must match backend coordinate transforms.

## Test and Build Signals
Build signals are successful compilation across configurations with and without tile blitting, legacy acceleration, and console rotation. Runtime signals come indirectly from fbcon text rendering, cursor shape changes, scroll behavior, and rotation modes using the shared structures without stale pointers or incorrect row/column translation.
