# Research: sources/linux/drivers/media/platform/sunxi/sun8i-di/sun8i-di.h

## Purpose
This header defines the Allwinner deinterlace register map, format/dimension constants, and driver context/device structures.

## Important APIs/Data Structures
Important macros cover module enable, frame control, bypass, input/output buffers, field control, strides, input/output formats, interrupts, deinterlace thresholds, flag buffers, scaler size/factor/coefficient registers, and min/max dimensions. `struct deinterlace_ctx` holds per-file V4L2 formats, flag buffers, previous source buffer, field state, and abort state. `struct deinterlace_dev` holds global V4L2, video, mem2mem, MMIO, clock, and reset resources.

## Control Flow
The header has no executable flow, but its register definitions are used by hardware setup, job execution, IRQ completion, and runtime PM initialization in `sun8i-di.c`.

## Dependencies
It includes V4L2 device, V4L2 mem2mem, vb2 V4L2, vb2 DMA-contig, and platform-device headers.

## Integration Points
The structures bridge file-handle context, mem2mem queue state, hardware register programming, and platform resources.

## Risks
Register and threshold constants are hardware-specific. Maximum dimensions also determine coherent flag-buffer size, so changing them affects memory allocation. Field-state fields must stay consistent with the IRQ state machine.

## Test/Build Signals
Build validation comes from `sun8i-di.c` using all structure fields and macros. Runtime validation includes correct register programming for NV12/NV21 and stable deinterlace output over repeated field toggles.
