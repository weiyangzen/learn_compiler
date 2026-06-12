# Research: sources/linux/drivers/media/platform/samsung/exynos-gsc/gsc-regs.c

## Purpose
This file is the G-Scaler register programming layer. It converts fields from `struct gsc_dev`, `struct gsc_ctx`, and their source/destination frames into MMIO writes for reset, interrupts, buffer masks, DMA addresses, image size, pixel format, scaler ratios, rotation, alpha, and shadow-register update.

## Important APIs/data structures
Public functions include `gsc_hw_set_sw_reset()`, `gsc_wait_reset()`, interrupt mask/enables, buffer masking, `gsc_hw_set_input_addr()`, `gsc_hw_set_output_addr()`, path/size/format programming, scaler setup, `gsc_hw_set_rotation()`, `gsc_hw_set_global_alpha()`, and `gsc_hw_set_sfr_update()`. It consumes `struct gsc_ctx`, `struct gsc_frame`, `struct gsc_scaler`, and `struct gsc_addr`. Register offsets and bitfields come from `gsc-regs.h` via `gsc-core.h`.

## Control flow
Callers reset the block, wait for reset completion, enable frame-done interrupts, unmask buffer slots, program input/output DMA addresses, then program the active context. Input configuration sets path, source offset/full/crop sizes, and input format. Output configuration sets destination offset/full/scaled sizes and output format. Scaling writes prescaler and main scaler ratios. Rotation and flip are encoded into input control bits. `gsc_hw_set_sfr_update()` sets the hardware bit that copies shadow-register values into active state.

## Dependencies
The file depends on Linux MMIO helpers (`readl`, `writel`), delay/jiffies helpers for reset polling, and V4L2 format constants. It relies on format helper predicates such as `is_rgb()` and `is_tiled()` and color/order fields defined in GSC core structures.

## Integration points
`gsc-m2m.c` calls these functions from the scheduled job path. The same register helpers can be shared with any GSC capture/output path that builds a `gsc_ctx`. The register definitions in `gsc-regs.h` are the hardware contract.

## Risks
Format selection is derived from component count and total depth; unsupported or inconsistent `gsc_fmt` metadata could select an incorrect hardware encoding. Several bitfields are updated by read-modify-write, so concurrent callers must serialize access; the mem2mem path does this with `gsc->slock`. Reset waits only 50 ms before returning `-EBUSY`. The `OEDER` spelling in some macros mirrors existing hardware macro names but is easy to mistype in future edits.

## Test/build signals
Compile-time signals are successful resolution of all GSC register macros and helper predicates. Runtime signals include reset completion, correctly masked/unmasked buffer slots, expected frame-done interrupts, and correct output for RGB/YUV, tiled, rotation, and alpha combinations.
