# Research: sources/linux/drivers/media/platform/st/stm32/dma2d/dma2d.h

## Purpose
This header defines the shared data model and low-level hardware API for the STM32 DMA2D V4L2 mem2mem driver. It bridges the V4L2 frontend in `dma2d.c` and register programming helpers in `dma2d-hw.c`.

## Important APIs and Data Structures
- `DMA2D_NAME` and `BUS_INFO` define video-device identity strings.
- `enum dma2d_op_mode` maps logical operations to hardware modes: M2M, M2M with pixel format conversion, M2M blend, and register-to-memory fill.
- `enum dma2d_cmode` lists DMA2D color modes for output and foreground/background inputs.
- `enum dma2d_alpha_mode` models alpha handling in pixel format conversion registers.
- `struct dma2d_fmt` maps a V4L2 fourcc to depth and DMA2D color mode.
- `struct dma2d_frame` stores dimensions, crop/offset fields, format pointer, ARGB constant/alpha fields, size, and sequence.
- `struct dma2d_ctx` is per-file state with mem2mem handle, capture/output/background frames, selected operation mode, controls, and colorimetry.
- `struct dma2d_dev` stores global V4L2/mem2mem/video device state, serialization primitives, MMIO base, clock, current context, and IRQ.
- The declared `dma2d_*` functions are the hardware programming API implemented by `dma2d-hw.c`.

## Control Flow
`dma2d.c` allocates `struct dma2d_ctx` on open, fills frames with defaults, and stores the device pointer. Queue and ioctl paths update `struct dma2d_frame`. When V4L2 mem2mem schedules work, `struct dma2d_dev::curr` points to the running context while low-level helpers program registers from the frame data. The IRQ handler uses `curr` to complete buffers and finish the job.

## Dependencies
The header depends on platform device declarations and V4L2 device/control headers. It assumes videobuf2 and V4L2 mem2mem details are included by implementation files where needed. Hardware helper declarations depend on `dma_addr_t` being available through included kernel headers in consumers.

## Integration Points
`dma2d.c` owns most structure instances and calls the declared helpers. `dma2d-hw.c` consumes `struct dma2d_dev` and `struct dma2d_frame` to program hardware. The local Makefile links both implementation files so these declarations resolve within the `stm32-dma2d` module.

## Risks
The frame struct contains crop/offset fields that are mostly reset but not fully exposed through selection ioctls in this driver, so future crop support must clarify semantics. `curr` is a single global pointer and requires strict serialization around hardware execution and interrupt handling. Color-mode enum values must remain compatible with hardware register expectations and the masks in `dma2d-regs.h`.

## Test and Build Signals
Compile success verifies struct and helper API consistency. Runtime validation includes correct per-context state isolation across multiple opens, stable `curr` handling under back-to-back mem2mem jobs, correct ARGB fill values, and no IRQ completion against a stale or NULL context.
