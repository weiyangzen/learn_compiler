# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_plane.c

## Purpose
Implements Loongson primary and cursor DRM planes, including format lists, atomic checks, framebuffer pin/unpin, primary framebuffer register updates, cursor updates, async cursor movement, LS7A1000 cursor quirks, and plane initialization.

## Important APIs/Data Structures
Public APIs are `lsdc_primary_plane_init()`, `ls7a1000_cursor_plane_init()`, and `ls7a2000_cursor_plane_init()`. Important operation tables are `lsdc_primary_plane_hw_ops`, `ls7a1000_cursor_hw_ops`, and `ls7a2000_cursor_hw_ops`. Supported formats are XRGB8888 for primary and ARGB8888 for cursor.

## Control Flow
Plane prepare pins BOs in VRAM and refs them; cleanup unpins/unrefs. Primary atomic update computes framebuffer GPU physical address plus source offset, writes FB address/stride, and updates format when needed. Cursor checks enforce 32x32 on LS7A1000 and 32x32 or 64x64 on LS7A2000. Cursor updates write position, BO address, and config; async update mutates current plane state for cursor-only moves.

## Dependencies
Depends on DRM atomic, framebuffer, GEM atomic helper, Loongson TTM BO helpers, register definitions, and central driver state.

## Integration Points
Plane init is called from `lsdc_modeset_init()` before CRTC init. CRTC code receives these plane objects and display hardware composes primary plus cursor per pipe.

## Risks
Primary format handling only programs XRGB8888 despite enum definitions for other pixel formats. Cursor negative coordinates are clamped to zero rather than supporting partially offscreen cursors. LS7A1000 pipe 1 cursor uses cursor0 hardware through quirk ops, so simultaneous cursor behavior is constrained.

## Test/Build Signals
Build signal is successful plane registration. Runtime signals include BO pinning logs, stable page flips, visible primary scanout, cursor size acceptance/rejection, and cursor movement through atomic async paths.
