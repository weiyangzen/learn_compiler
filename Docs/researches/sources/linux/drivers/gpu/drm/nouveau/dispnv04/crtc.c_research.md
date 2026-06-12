# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv04/crtc.c

## Purpose

This file implements the legacy NV04 display CRTC path for Nouveau. It creates CRTCs and primary planes, programs VGA/extended CRTC/RAMDAC state, handles DPMS, gamma, cursor image upload, framebuffer base changes, vblank events, and non-atomic page flips.

## Important APIs/Data Structures

- `nv04_crtc_create()` allocates `struct nouveau_crtc`, creates the primary plane and CRTC, allocates cursor VRAM, initializes cursor callbacks, and registers head/vblank events.
- `nv_crtc_mode_set_vga()`, `nv_crtc_mode_set_regs()`, and `nv_crtc_calc_state_ext()` build the register state for a mode.
- `nv_crtc_save()` and `nv_crtc_restore()` bridge to `nouveau_hw_save_state()` and `nouveau_hw_load_state()`.
- `nv04_crtc_do_mode_set_base()` updates framebuffer offset, pitch, pixel depth, palette, and arbitration values.
- `struct nv04_page_flip_state` tracks pending page-flip event data.
- `nv04_flip_complete()` handles NVIF flip completion events.

## Control Flow

Mode set pins the new framebuffer, unlocks VGA shadow state, calculates VGA timing registers, prepares extended CRTC/RAMDAC state, and calculates VPLL values. Commit loads the prepared mode state, sets the framebuffer base, handles big-endian swap state, enables DPMS, and turns vblank on. Base updates pin buffers, update pitch/depth registers, set the scanout base, and recalculate FIFO arbitration. Cursor setup maps the userspace GEM object, converts or copies 64x64 cursor pixels into the hardware cursor buffer, sets offset, and shows the cursor. Page flips pin/synchronize the new BO, queue a flip state, emit push-buffer commands, arm the vblank event at completion, and then update the CRTC base in the event callback.

## Dependencies

This file depends on DRM legacy modeset helper callbacks, DRM plane helpers, vblank helpers, Nouveau BO/GEM/TTM/fence/channel code, NVIF head/event/push interfaces, BIOS PLL parsing, clock programming, and local helpers from `hw.h`, `disp.h`, `cursor.c`, and `arb.c`.

## Integration Points

`disp.c` creates these CRTCs during NV04 display initialization. Encoder helpers in `dac.c` and `dfp.c` depend on CRTC ownership and mode state. `hw.c` saves/loads the register state that this file prepares. `arb.c` supplies FIFO values. The top-level Nouveau display code routes vblank enable/disable and scanout position callbacks.

## Risks

This is non-atomic legacy modesetting with many ordering requirements. PLL, VGA shadow, DPMS, BO pinning, and event-lock operations must occur in the right order to avoid lockups, stale scanout, or leaked vblank references. Cursor conversion differs before and after NV11 and has endian handling. Page-flip failure paths must unpin/reserve/unreserve BOs and drop vblank references correctly.

## Test/Build Signals

Build signals include successful linkage with NVIF push/event, Nouveau BO, and display helpers. Runtime signals include mode set, gamma ramp updates, cursor set/move, base panning, synchronous and async page flips, vblank timestamps, suspend/resume state restore, and operation on one-head and two-head legacy cards.
