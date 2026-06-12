# Research: sources/linux/drivers/media/platform/st/sti/bdisp/bdisp-reg.h

## Purpose
This header defines the hardware ABI for BDISP programming: the DMA node layout, MMIO register offsets, and bitfields used to describe blit inputs, outputs, filters, matrices, interrupts, and queue control.

## Important APIs/data structures
`struct bdisp_node` is the central descriptor. Its fields mirror BDISP register groups for general control, target, source planes, clipping, filtering, color matrices, pace, deinterlacing, and gradient state. The header also defines offsets such as `BLT_CTL`, `BLT_ITS`, `BLT_AQ1_CTL`, node register offsets, filter coefficient base registers, and values such as `BLT_CTL_RESET`, `BLT_ITS_AQ1_LNA`, `BLT_AQ1_CTL_CFG`, `BLT_INS_*`, `BLT_TTY_*`, and BDISP color format IDs.

## Control flow
There is no executable flow. The V4L2/hardware code fills `struct bdisp_node` instances in memory, writes queue control and node pointer registers using these constants, then decodes IRQ/status bits using the same definitions.

## Dependencies
The header assumes Linux integer types and `BIT()` are available through including C files. It is consumed by `bdisp-hw.c` and implicitly by any debug code that wants to interpret copied nodes.

## Integration points
This file is the boundary between driver-level frame descriptions and hardware-level programming. Format values map V4L2 formats from `bdisp-v4l2.c` to target/source type register fields. Interrupt masks and queue control constants connect `bdisp-hw.c` to `bdisp-v4l2.c` completion handling.

## Risks
Any offset or bit definition error directly affects MMIO writes or DMA descriptor interpretation. The descriptor structure layout is especially sensitive: adding padding, changing order, or using a mismatched field width would break firmware/hardware consumption of node lists.

## Test/build signals
Compilation verifies only that constants and `struct bdisp_node` are syntactically available. Real validation requires hardware tests that exercise reset, queue start, IRQ clear, scaling filters, colorspace matrices, and each advertised V4L2 pixel format.
