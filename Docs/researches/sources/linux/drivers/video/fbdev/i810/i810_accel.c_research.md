# Research: sources/linux/drivers/video/fbdev/i810/i810_accel.c

## Purpose

This file implements the Intel i810/i815 framebuffer acceleration backend. It translates fbdev rectangle fill, copy, monochrome image blit, front-buffer panning, synchronization, and ring-buffer initialization requests into i810 BLT engine command sequences.

## Important APIs/Data Structures

- `i810fb_fillrect`, `i810fb_copyarea`, `i810fb_imageblit`, `i810fb_sync`, `i810fb_load_front`, and `i810fb_init_ringbuffer` are the exported entry points declared by `i810_main.h`.
- `i810fb_rop[]` maps fbdev ROP identifiers to hardware ROP constants.
- `PUT_RING()` writes dwords into `par->iring.virtual`, advances `par->cur_tail`, and wraps by `RING_SIZE_MASK`.
- The code uses `struct fb_info`, `struct i810fb_par`, and the per-device ring-buffer fields `iring`, `cur_tail`, `dev_flags`, `pitch`, `depth`, and `blit_bpp`.

## Control Flow

Public fbdev operations first decide whether hardware acceleration is usable. If acceleration is disabled, a lockup was detected, the depth is unsupported, or image blit is not 1 bpp, they fall back to `cfb_fillrect`, `cfb_copyarea`, or `cfb_imageblit`.

Accelerated paths calculate byte offsets from fbdev coordinates, then emit ring commands through helpers:

- `color_blit()` handles solid fills.
- `source_copy_blit()` handles screen-to-screen copies and adjusts copy direction for overlapping rectangles.
- `mono_src_copy_imm_blit()` embeds source bitmap dwords in the ring for text and monochrome image expansion.
- `load_front()` flushes the parser and emits a front-buffer base update when accelerated panning is available.

`wait_for_space()` polls the hardware ring head until enough free bytes exist. `wait_for_engine_idle()` waits for full ring space and `INSTDONE` completion. Both mark `LOCKUP` and lower `info->pixmap.scan_align` if the engine does not respond.

## Dependencies

The file includes Linux fbdev headers plus `i810_regs.h`, `i810.h`, and `i810_main.h`. It depends on register offsets such as `IRING`, `INSTDONE`, `DPLYBASE`, and error registers, and on hardware command constants from the i810 private headers. `flush_cache()` is supplied by `i810_main.h`.

## Integration Points

`i810_main.c` installs these functions in `i810fb_ops` and calls `i810fb_init_ringbuffer()` during PCI probe. `i810fb_load_front()` is used by panning in `i810_main.c`. The fallback `cfb_*` functions preserve fbdev behavior when acceleration is unavailable.

## Risks

Ring free-space arithmetic and tail wrap handling are central correctness risks. A bad command length, pitch, or address can hang the BLT engine. On lockup, the driver permanently avoids acceleration, so false positives degrade performance. `mono_src_copy_imm_blit()` casts image data to `u32 *`, making its padding assumptions important for alignment and size.

## Test/Build Signals

Build coverage requires `CONFIG_FB_I810` and the i810 private headers. Runtime signals include successful accelerated console drawing, panning without artifacts, absence of "ringbuffer lockup!!!" or "accel engine lockup!!!" messages, and correct fallback behavior with acceleration disabled or 32 bpp depth.
