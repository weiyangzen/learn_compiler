# Research: sources/linux/drivers/media/platform/samsung/s3c-camif/camif-regs.c

## Purpose
This file is the CAMIF MMIO programming layer. It translates `camif_dev` and `camif_vp` state into register writes for reset, input bus configuration, source format, crop, DMA output addresses and bursts, target format, flip, scaler, capture enable/disable, IRQ handling, test pattern, color effects, and register dumps.

## Important APIs/Data Structures
The public API includes `camif_hw_reset()`, `camif_hw_clear_pending_irq()`, `camif_hw_clear_fifo_overflow()`, `camif_hw_set_camera_bus()`, `camif_hw_set_source_format()`, `camif_hw_set_camera_crop()`, `camif_hw_set_output_addr()`, `camif_hw_set_output_dma()`, `camif_hw_set_target_format()`, `camif_hw_set_scaler()`, `camif_hw_enable_scaler()`, `camif_hw_enable_capture()`, and `camif_hw_disable_capture()`.

## Control Flow
Higher layers call these functions during stream start, IRQ processing, and deferred configuration. Setup usually flows from input bus/source/crop programming into video-path target/scaler/DMA programming, then scaler/capture enable. Capture enable increments `camif->stream_count` and sets global capture only for the first stream; disable decrements and clears global capture when the last path stops.

## Dependencies
It depends on `camif-regs.h` register offsets and bit definitions, `camif-core.h` state/format structs, V4L2 media bus codes, and `readl`/`writel` MMIO primitives. SoC-specific behavior is controlled by `variant->ip_revision`, `has_img_effect`, and `vp_offset`.

## Integration Points
`camif-capture.c` is the main caller. It uses this file from vb2 start/stop, the IRQ handler, buffer queueing, and control updates. `camif-core.c` provides variant data and mapped `io_base`.

## Risks
Register bit layouts differ between S3C244x and S3C6410, especially scaler, target format, FIFO overflow, offset, and preview/codec behavior. DMA burst calculation assumes aligned widths and warns on invalid geometry. `stream_count` updates occur under caller locking and must remain balanced.

## Test/Build Signals
Build signals are successful linkage with `camif-capture.c`. Runtime signals include correct capture start/stop, no FIFO overflow warnings, valid buffer addresses in debug logs, and readable register dumps through `camif_hw_dump_regs()`.
