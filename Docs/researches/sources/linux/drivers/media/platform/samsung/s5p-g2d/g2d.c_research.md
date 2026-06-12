# Research: sources/linux/drivers/media/platform/samsung/s5p-g2d/g2d.c

## Purpose
This file implements the V4L2 mem2mem driver for the Samsung S5P/Exynos G2D accelerator. It exposes a single M2M video node for 2D copy, crop/compose, scale, flip, and color-effect inversion operations.

## Important APIs/Data Structures
Key objects are `struct g2d_dev`, `struct g2d_ctx`, `struct g2d_frame`, `struct g2d_fmt`, and `struct g2d_variant`. The file defines RGB format tables, default frame state, vb2 queue operations, V4L2 file/ioctl operations, mem2mem `device_run`, ISR, platform probe/remove, and Device Tree matches for G2D 3.x and 4.x revisions.

## Control Flow
On open, a per-file context is allocated, default input/output frames are installed, mem2mem queues are initialized, and controls are created. Format and selection ioctls update per-context frame dimensions, crop/compose rectangles, stride, size, and format. `device_run()` enables the gate clock, resets hardware, programs source/destination buffers and operations, then starts BitBLT. `g2d_isr()` clears the interrupt, disables the gate clock, completes source and destination buffers, copies timestamp metadata, and finishes the mem2mem job.

## Dependencies
It depends on V4L2 mem2mem, vb2 DMA-contig, V4L2 controls, platform resources, clocks `sclk_fimg2d` and `fimg2d`, and low-level helpers in `g2d-hw.c`.

## Integration Points
Probe registers the V4L2 device, mem2mem device, and `/dev/video*` node. Device Tree compatible data selects `TYPE_G2D_3X` or `TYPE_G2D_4X`, affecting stretch programming.

## Risks
Selection handling rejects negative offsets but does not deeply clamp rectangles against image bounds. The ISR uses `BUG_ON()` for unexpected missing context/buffers. Clock gate enable/disable is per job and must remain balanced with IRQ completion.

## Test/Build Signals
Build requires `CONFIG_VIDEO_SAMSUNG_S5P_G2D`. Runtime signals include video node registration, successful mem2mem streamon/QBUF/DQBUF cycles, interrupt completion, and correct output for copy, scale, flip, and negative color effect.
