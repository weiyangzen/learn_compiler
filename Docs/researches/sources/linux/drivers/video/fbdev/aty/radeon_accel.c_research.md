# Research: sources/linux/drivers/video/fbdev/aty/radeon_accel.c

## Purpose

`radeon_accel.c` implements Radeon fbdev 2D acceleration helpers. It provides accelerated rectangle fill and copy operations, software image blits after engine synchronization, explicit sync, and 2D engine reset/initialization for Radeon-family adapters.

## Important APIs and Data Structures

- `radeonfb_fillrect()`, `radeonfb_copyarea()`, `radeonfb_imageblit()`, and `radeonfb_sync()` are fbdev-facing acceleration callbacks.
- `radeonfb_engine_reset()` performs graphics engine soft reset and cache/host path reset.
- `radeonfb_engine_init()` disables 3D, resets the engine, sets pitch/offset registers, endian/data type state, scissors, GUI master control, line/brush/source colors, write mask, and idles the engine.
- `radeon_fixup_offset()` rereads `MC_FB_LOCATION` and updates default/source/destination pitch-offset registers before each accelerated op if firmware or X changed local framebuffer base.
- `radeonfb_prim_fillrect()` and `radeonfb_prim_copyarea()` emit the register sequences for already-clipped primitive operations.

## Control Flow

- Public fill/copy functions first ignore work when fbdev state is not running, then fall back to `cfb_*` helpers if hardware acceleration is disabled.
- Before accelerated fill/copy, `radeon_fixup_offset()` verifies chip-local framebuffer base and rewrites pitch/offset registers when it differs from cached state.
- Fill clips the requested rectangle to virtual resolution, selects a solid brush color through the pseudo-palette for non-8-bpp modes, flushes/cleans the destination cache, sets top-left drawing direction, and writes destination coordinate/size registers.
- Copy clips source and destination against virtual resolution, chooses reverse x/y directions for overlapping copies, flushes/cleans cache, writes source/destination coordinates, and emits height/width.
- Image blit and explicit sync call `radeon_engine_idle()` before returning to software image rendering or reporting idle.
- Engine reset saves relevant clock/host/reset state, forces memory clocks on, applies different soft-reset masks for R300 variants versus older chips, resets the host data path, then restores clock/reset registers.
- Engine init resets, configures 2D destination cache policy, rereads framebuffer local base, programs pitch/offset registers, handles endian data type, sets default scissors and GUI state, clears line/brush/source registers, and idles.

## Dependencies

- Uses Radeon register definitions and helper macros/functions from the local Radeon fbdev driver environment, including `INREG`, `OUTREG`, `INPLL`, `OUTPLL`, `OUTPLLP`, `radeon_fifo_wait()`, `radeon_engine_flush()`, `radeon_engine_idle()`, and `radeon_get_dstbpp()`.
- Depends on `struct radeonfb_info` fields such as `pitch`, `fb_local_base`, `depth`, `dp_gui_master_cntl`, and `pseudo_palette`.
- Uses fbdev software fallbacks `cfb_fillrect`, `cfb_copyarea`, and `cfb_imageblit`.

## Integration Points

- Radeon base code is expected to install these functions in its fbdev operations and call `radeonfb_engine_init()` during setup or mode restore.
- Backlight and power-management code can call `radeon_engine_idle()` around panel register changes, so this acceleration file's idle/reset behavior affects display power operations too.
- The X handoff workaround in `radeon_fixup_offset()` is specifically an integration guard for firmware/X driver state changes before fbcon acceleration resumes.

## Risks

- Register programming assumes valid depth-to-destination-bpp mapping and correct pitch; stale `rinfo->pitch` or depth would corrupt drawing.
- The X handoff workaround protects against changed framebuffer base, but only for accelerated fill/copy paths; other engine users still need proper initialization or idle sequencing.
- Clipping prevents out-of-range rectangles but uses unsigned arithmetic after copying dimensions, so zero-size and boundary behavior must remain carefully ordered.
- R300 reset behavior differs from older chips and contains a FIXME for a cache mode bit, indicating uncertain hardware semantics.
- Image blit always idles and falls back to software, so text rendering performance and ordering rely on correct synchronization rather than hardware glyph blits.

## Test and Build Signals

- Build coverage requires Radeon fbdev acceleration support and register definitions for both R300 and non-R300 variants.
- Runtime tests should cover fill/copy clipping, overlapping copy directions, 8-bpp and truecolor fills, mode switches after X or firmware handoff, and `FBINFO_HWACCEL_DISABLED` fallback.
- Engine reset/init tests should run across R300 and pre-R300 hardware where possible, followed by visual checks for fills, scrolls, and cache coherency.
- Sync behavior should be exercised through fbcon scrolling, image blits, suspend/resume, and repeated acceleration enable/disable transitions.
