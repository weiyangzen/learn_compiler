# Research: sources/linux/drivers/media/platform/samsung/s5p-g2d/g2d-hw.c

## Purpose
This file is the low-level register writer for the Samsung S5P/Exynos G2D 2D accelerator. It programs source/destination geometry, DMA addresses, color formats, ROP, flip, scaling, command mode, interrupt enable, start, and interrupt clear.

## Important APIs/Data Structures
The API is the set of `g2d_*` helpers declared in `g2d.h`: `g2d_reset()`, `g2d_set_src_size()`, `g2d_set_src_addr()`, `g2d_set_dst_size()`, `g2d_set_dst_addr()`, `g2d_set_rop4()`, `g2d_set_flip()`, `g2d_set_v41_stretch()`, `g2d_set_cmd()`, `g2d_start()`, and `g2d_clear_int()`. It consumes `struct g2d_dev`, `struct g2d_frame`, and `variant->hw_rev`.

## Control Flow
`device_run()` in `g2d.c` calls these helpers after selecting source/destination buffers. Setup writes source registers, destination registers, optional v4.1 scaling ratios, command bits, then `g2d_start()`. The ISR calls `g2d_clear_int()` after completion.

## Dependencies
It depends on `g2d.h` for driver structs and `g2d-regs.h` for register offsets, color encodings, ROP values, command bits, and hardware revision constants.

## Integration Points
This is the sole MMIO abstraction for `g2d.c`. It assumes `d->regs` is mapped by probe and the relevant clocks are enabled before register writes.

## Risks
Scaling behavior differs between G2D 3.x and 4.x: v3 uses a command bit, while v4.1 programs inverse scale factors. Register writes use masked 12-bit coordinate and 16-bit stride fields, so invalid higher-level geometry can be truncated.

## Test/Build Signals
Successful linkage with `g2d.c` verifies function coverage. Runtime signals are completed mem2mem jobs, correct scaled/flipped output, and IRQ completion after `BITBLT_START_REG` is written.
