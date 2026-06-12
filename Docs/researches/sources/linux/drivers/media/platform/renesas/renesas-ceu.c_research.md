# Research: sources/linux/drivers/media/platform/renesas/renesas-ceu.c

## Purpose

`renesas-ceu.c` implements the Renesas Capture Engine Unit camera capture driver. It bridges a parallel camera subdevice to a V4L2 capture video node and writes captured frames to DMA-contiguous vb2 buffers.

## Important APIs/Data Structures

- `struct ceu_device` owns MMIO registers, V4L2 device, video node, vb2 queue, async notifier, selected subdevice, active buffer, capture list, locks, IRQ mask, and active pixel format.
- `struct ceu_subdev` tracks async-bound sensors plus bus flags and the selected media-bus format.
- `struct ceu_mbus_fmt` and `struct ceu_fmt` describe supported bus ordering and memory formats, including YUYV permutations and NV12/NV16 variants.
- `ceu_fops`, `ceu_ioctl_ops`, `ceu_vb2_ops`, and `ceu_notify_ops` are the main V4L2, vb2, and async-notifier contracts.

## Control Flow

Probe allocates `ceu_device`, maps registers, requests the CEU IRQ, enables runtime PM, registers the V4L2 device, initializes an async notifier, and parses either device tree graph endpoints or legacy platform data. When the notifier completes, the driver initializes the vb2 capture queue, selects a primary subdevice, discovers an initial media-bus format, applies a default capture format, and registers the video node.

Format negotiation calls the remote sensor pad `set_fmt` with a candidate media-bus code, falls back to the current bus code if necessary, adopts the sensor-returned size because CEU cannot scale, and calculates plane sizes. STREAMON programs CEU interface registers, starts the sensor stream, selects the first queued buffer, enables interrupts, and triggers one-frame capture. `ceu_irq()` handles capture-end and VBP error interrupts, completes the active buffer, advances to the next queued buffer, and restarts capture for continuous streaming. STREAMOFF stops the subdevice, returns active and queued buffers as errors, and soft-resets CEU.

## Dependencies

The driver depends on V4L2 async/fwnode APIs, media bus format helpers, videobuf2 DMA-contig, runtime PM, platform IRQ/MMIO helpers, device tree graph parsing, and optional legacy `ceu_platform_data`.

## Integration Points

External integration is through a V4L2 capture MPLANE node and through sensor subdevices connected by async notifier records. Platform integration uses OF compatibles for RZ-era CEU and legacy platform data for SH4-style systems, with per-platform IRQ clear masks supplied by `struct ceu_data`.

## Risks

The code has hardware-specific assumptions around 8-bit parallel YUYV bus formats, no scaling, and fixed CAMOR offsets. Buffer error handling is sensitive in start/stop and IRQ paths because the driver operates one active buffer plus a queued list. Bus-order conversion between sensor output and memory pixel formats can easily regress if new formats are added without matching CAMCR/CDOCR programming.

## Test/Build Signals

Build signals include successful compilation with V4L2 async, vb2 DMA-contig, and platform media support. Runtime signals include async sensor binding, video node registration, successful default NV16 setup, STREAMON triggering CEU captures, IRQ-driven buffer sequence increments, clean VBP/error reporting, and no soft-reset timeout during STREAMOFF.
