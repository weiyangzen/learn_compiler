# Research: sources/linux/drivers/media/platform/sunxi/sun8i-rotate/sun8i-rotate.h

## Purpose
This header defines the DE2 rotate register map, hardware format constants, dimension bounds, and driver context/device structures.

## Important APIs/Data Structures
Important macros cover global control, interrupt status/enable, input/output formats, sizes, pitches, addresses, burst lengths, mode, hardware format codes, and min/max dimensions. `struct rotate_ctx` stores per-file formats, controls, and flip/rotate state. `struct rotate_dev` stores global V4L2, video, mem2mem, MMIO, clock, and reset resources.

## Control Flow
The header has no executable flow. Its macros are used by `rotate_device_run`, interrupt handling, format preparation, and runtime PM in `sun8i_rotate.c`.

## Dependencies
It includes V4L2 controls/device/mem2mem, vb2 V4L2, vb2 DMA-contig, and platform-device headers.

## Integration Points
The structures connect V4L2 file handles, mem2mem queue contexts, controls, and platform resources. Register constants provide the hardware contract for programming copy/rotate operations.

## Risks
Hardware address high registers are written as zero in the implementation, so DMA address width assumptions matter. Dimension and alignment constants shape userspace-visible limits.

## Test/Build Signals
Build validation comes from `sun8i_rotate.c` using the structures and macros. Runtime validation includes correct flip/rotation controls and interrupt completion.
