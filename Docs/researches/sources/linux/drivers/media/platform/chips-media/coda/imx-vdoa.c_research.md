# Research: sources/linux/drivers/media/platform/chips-media/coda/imx-vdoa.c

## Purpose
`imx-vdoa.c` implements the i.MX6 Video Data Order Adapter helper. It exposes a small context API for converting CODA/VPU tiled or ordered source data into linear V4L2 destination formats and registers the `imx-vdoa` platform driver.

## Important APIs/data structures
The exported API consists of `vdoa_context_create()`, `vdoa_context_configure()`, `vdoa_device_run()`, `vdoa_wait_for_completion()`, and `vdoa_context_destroy()`. `struct vdoa_data` owns the device, clock, MMIO base, and current context. `struct vdoa_ctx` tracks completion, source/destination queue metadata, and submitted/completed job counters. `struct vdoa_q_data` stores width, height, stride, size, and pixel format. Register macros define VDOA control, interrupt, frame geometry, source/destination base, stride, chroma offset, and status fields.

## Control flow
Probe enables 32-bit coherent DMA, allocates driver data, obtains the clock and MMIO resource, registers a threaded IRQ, and stores platform data. A client creates a context, which prepares the VDOA clock and initializes a completion. Configuration validates 16-pixel aligned dimensions and currently accepts YUYV or NV12 output, then derives source and destination layout parameters. `vdoa_device_run()` serializes against any current job, writes frame size, strides, source/destination addresses, chroma offsets, enables end/error interrupts, and starts the hardware. The IRQ disables interrupts, acknowledges status, reports transfer errors, increments completion accounting, and completes the context.

## Dependencies
The file depends on Linux platform driver, clock, interrupt, DMA, completion, and V4L2 pixel-format APIs. It includes `imx-vdoa.h` for its exported interface and relies on device tree compatible string `fsl,imx6q-vdoa`.

## Integration points
CODA or other media drivers can use the exported VDOA API when `CONFIG_VIDEO_IMX_VDOA` is enabled. The public API hides platform-device details from clients; callers provide DMA addresses and negotiated dimensions/format. Runtime integration is through shared V4L2 pixel formats and DMA-contiguous buffers.

## Risks
The implementation has a single `curr_ctx` and serializes by waiting for the previous transfer; concurrent clients depend on this coarse serialization. `vdoa_wait_for_completion()` has a 300 ms timeout and does not inspect transfer-error status beyond IRQ logging. Format support is narrow: configuration permits YUYV and NV12, while `vdoa_device_run()` also checks NV21 for chroma offset handling even though NV21 is rejected by configuration. Address writes use `u32 val`, so the coherent DMA mask and platform constraints must keep addresses below 4 GiB.

## Test/build signals
Build signals include successful compilation of the platform driver and exported symbols. Runtime signals include probe success, IRQ delivery, absence of timeout messages, correct completion accounting, and correct output layout for YUYV/NV12 transfers. Error paths can be observed through logged AXI read/write errors and timeout returns.
