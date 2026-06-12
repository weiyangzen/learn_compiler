# Research: sources/linux/drivers/gpu/drm/radeon/radeon_cursor.c

## Purpose
This file implements hardware cursor programming for Radeon CRTCs. It pins cursor GEM buffers, writes ASIC-family-specific cursor registers, moves/hides/shows cursors, handles hot spots and offscreen clipping, and restores cursor state after modeset or reset.

## Important APIs/Data Structures
- `radeon_crtc_cursor_set2()` is the DRM cursor-set callback that installs or disables a cursor buffer.
- `radeon_crtc_cursor_move()` updates cursor position through `radeon_cursor_move_locked()`.
- `radeon_cursor_reset()` reprograms the current cursor after display state changes.
- Internal helpers `radeon_lock_cursor()`, `radeon_hide_cursor()`, and `radeon_show_cursor()` abstract register differences between DCE4+, AVIVO, and legacy hardware.
- Key state lives in `struct radeon_crtc`: cursor BO, address, width/height, max dimensions, hot spot, last x/y, out-of-bounds flag, CRTC offset/id, and legacy display base address.

## Control Flow
Setting a cursor with handle zero hides it and unpins any previous BO. Otherwise the function validates dimensions against the CRTC maximum, looks up the GEM object, reserves and pins it into VRAM, locks cursor updates, adjusts the stored x/y if the hot spot or dimensions changed, moves the cursor if needed, shows it, unlocks cursor updates, then unpins/releases the old cursor BO.

Moving a cursor locks update registers, records requested x/y, applies AVIVO or legacy viewport offsets, computes negative-origin hot spot clipping, handles an AVIVO pre-DCE6 dual-CRTC boundary workaround, hides the cursor if it is fully out of bounds, and otherwise writes position, hot spot, size, and legacy offset registers. If a cursor had been hidden for out-of-bounds movement and comes back into range, it is shown again.

Show/hide and lock operations choose register sequences by ASIC class. DCE4 writes Evergreen cursor surface high/low address and control registers, AVIVO writes D1/D2 surface and control registers, and legacy hardware writes offset and CRTC control bits relative to the display base.

## Dependencies
This file depends on DRM CRTC and GEM file APIs, Radeon BO reserve/pin/unpin helpers, Radeon register macros, ASIC-family predicates, and cursor register definitions from Radeon headers. It assumes cursor images are already in the hardware-supported 24-bit plus alpha/pre-multiplied layout expected by the selected cursor mode.

## Integration Points
DRM CRTC cursor callbacks call `radeon_crtc_cursor_set2()` and `radeon_crtc_cursor_move()`. Modeset and resume paths can call `radeon_cursor_reset()` to restore the pinned cursor. The code interacts with Radeon memory management by pinning cursor BOs in VRAM and with CRTC state by using viewport coordinates and mode dimensions.

## Risks
Legacy hardware has only a 27-bit cursor offset limit, so pinning uses a restricted address range outside AVIVO. Cursor register programming is highly ASIC-specific; using the wrong path can leave stale or invisible cursors. The AVIVO pre-DCE6 boundary workaround reduces cursor width to avoid hardware issues with 128-pixel boundaries and dual active CRTCs. Error handling after pin failures must release GEM references. Hot spot changes intentionally adjust cursor position, so callers relying on raw x/y must account for that behavior.

## Test/Build Signals
Build signals include Radeon BO helpers, DRM GEM lookup, CRTC structures, and register definitions for legacy, AVIVO, and Evergreen cursor blocks. Runtime signals include successful cursor enable/disable, movement with negative coordinates and hot spots, correct clipping at CRTC boundaries, no visible cursor when out of bounds, cursor restoration after modeset/reset, successful VRAM pin/unpin accounting, and no register errors across legacy, AVIVO, and DCE4+ hardware paths.
