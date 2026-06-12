# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv04/cursor.c

## Purpose

This file provides the NV04 hardware cursor callback implementation used by `nv04_crtc_create()`. It supplies show/hide, position, and VRAM offset programming for legacy Nouveau CRTCs.

## Important APIs/Data Structures

- `nv04_cursor_show()` and `nv04_cursor_hide()` call `nv_show_cursor()` for the target head.
- `nv04_cursor_set_pos()` writes `NV_PRAMDAC_CU_START_POS` and stores the saved cursor coordinates.
- `nv04_cursor_set_offset()` encodes the cursor buffer address into extended CRTC registers and applies double-scan and NV40 cursor fixups.
- `nv04_cursor_init()` installs these callbacks into `struct nouveau_crtc`.

## Control Flow

CRTC creation allocates a cursor BO, then calls `nv04_cursor_init()`. Later, cursor image upload in `crtc.c` updates `nv_crtc->cursor.offset`; the callback writes address fragments to `NV_CIO_CRE_HCUR_ADDR0/1/2` and optionally fixes NV40 hardware cursor state. Cursor move updates saved coordinates and writes the RAMDAC start-position register. Show/hide toggles hardware visibility.

## Dependencies

The file depends on DRM mode flags, Nouveau CRTC structures, register helpers from `hw.h`, register constants from `nouveau_reg.h`, and the external helper functions `nv_show_cursor()` and `nv_fix_nv40_hw_cursor()`.

## Integration Points

`crtc.c` owns cursor BO allocation and image conversion, while this file owns hardware pointer/position programming. Suspend/resume in `disp.c` reuses the saved coordinates and `set_offset()` callback to restore cursor state after BO repinning.

## Risks

Cursor address encoding is split across VGA CRTC registers and assumes the cursor BO offset is in the expected VRAM address space. Double-scan modes require an extra register bit. NV40-family hardware needs a fixup after cursor address writes. Incorrect saved positions would make resume restore the cursor at the wrong location.

## Test/Build Signals

Build success requires `nv04_cursor_init()` to be visible to `crtc.c`. Runtime validation includes setting a 64x64 cursor, moving it across both heads, hiding/showing it, testing double-scan modes, and verifying cursor restoration after suspend/resume.
