# Research: sources/linux/drivers/media/platform/st/stm32/dma2d/dma2d.c

## Purpose
This file implements the V4L2 mem2mem frontend and platform driver for the STM32 DMA2D Chrom-Art Accelerator. It exposes DMA2D as a `/dev/video*` memory-to-memory device for copy, pixel-format conversion, and register-to-memory color fill operations.

## Important APIs and Data Structures
- `formats[]` maps V4L2 pixel formats to DMA2D color modes and bit depth for ARGB32, RGB24, RGB565, ARGB555, and ARGB444.
- `def_frame` initializes capture/output/background frame defaults.
- vb2 callbacks `dma2d_queue_setup`, `dma2d_buf_prepare`, `dma2d_buf_queue`, `dma2d_start_streaming`, and `dma2d_stop_streaming` define queue behavior.
- `dma2d_ctrl_ops` supports `V4L2_CID_COLORFX` and `V4L2_CID_COLORFX_RGB`, selecting R2M color-fill mode and color values.
- `dma2d_ioctl_ops` exposes mem2mem format and buffer ioctls.
- `device_run()` programs hardware using `dma2d_config_fg()`, `dma2d_config_out()`, `dma2d_config_common()`, and `dma2d_start()`.
- `dma2d_isr()` completes source/destination buffers and finishes the mem2mem job on transfer completion.

## Control Flow
Probe maps registers, gets/prepares the `dma2d` clock gate, requests IRQ, registers a V4L2 device, allocates a video device, initializes V4L2 mem2mem support, and registers the video node. Open allocates `struct dma2d_ctx`, initializes default frames and colorimetry, creates a mem2mem context with two vb2 queues, initializes V4L2 file handle state, and sets controls.

Userspace negotiates capture/output formats through shared enum/g/try/s callbacks. `TRY_FMT` clamps dimensions to `MAX_WIDTH`/`MAX_HEIGHT`, fixes unsupported pixel formats to the first supported format, and calculates bytesperline/sizeimage. `S_FMT` rejects busy queues, stores frame format/size, resets crop fields, and propagates output colorimetry to capture. When a job runs, the driver picks queued source/destination buffers, copies metadata, enables the clock, programs foreground and output registers, selects M2M or M2M_PFC based on source/capture fourcc unless R2M was requested, starts hardware, and waits for the IRQ completion path.

## Dependencies
The driver depends on V4L2 mem2mem, V4L2 ioctls/events/controls, videobuf2 DMA-contig, platform resources, clock and IRQ APIs, Open Firmware matching, and local `dma2d.h`/`dma2d-regs.h`. It relies on `dma2d-hw.c` for actual MMIO programming.

## Integration Points
The local STM32 Makefile links this file with `dma2d-hw.c` into `stm32-dma2d.o` under `CONFIG_VIDEO_STM32_DMA2D`. The OF compatible is `st,stm32-dma2d`. Userspace integrates through a V4L2 mem2mem video node named `stm-dma2d` with `V4L2_CAP_VIDEO_M2M | V4L2_CAP_STREAMING`.

## Risks
There is no explicit mem2mem `job_abort` callback, so cancellation relies on framework teardown and stop-streaming buffer draining. `device_run()` unlocks only after starting hardware and leaves error paths that jump to unlock without completing buffers if clock enable or buffer lookup fails. R2M mode still fetches and configures a foreground source buffer before mode selection, so color-fill users must still satisfy queue requirements. Blend support is marked TODO, even though background structures and low-level config exist.

## Test and Build Signals
Build signals include successful module linkage with `dma2d-hw.o` and availability of `CONFIG_VIDEO_STM32_DMA2D`. Runtime signals include video node registration, format enumeration for the five supported formats, successful M2M copies, M2M_PFC conversion between different formats, R2M color fill via `V4L2_CID_COLORFX_SET_RGB`, transfer-complete IRQs, and clean buffer completion on streamoff.
