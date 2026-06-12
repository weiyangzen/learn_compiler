# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-lite-reg.c

## Purpose
This file contains low-level register programming helpers for the Exynos FIMC-LITE camera host interface. It abstracts reset, interrupt control, input bus setup, source format, crop/window programming, DMA output setup, buffer address registers, and diagnostic register dumps.

## Important APIs/Data Structures
The exported helpers include `flite_hw_reset()`, interrupt helpers, capture start/stop, test-pattern control, `flite_hw_set_camera_bus()`, `flite_hw_set_source_format()`, `flite_hw_set_window_offset()`, `flite_hw_set_output_dma()`, `flite_hw_set_dma_buffer()`, and `flite_hw_mask_dma_buffer()`. Inputs are primarily `struct fimc_lite`, `struct flite_frame`, `struct fimc_source_info`, and `struct flite_buffer`.

## Control Flow
Hardware reset requests software reset and polls readiness before asserting reset. Source setup maps media-bus codes to hardware format/order fields and writes source dimensions. Bus setup selects MIPI versus parallel input and applies polarity inversions for parallel buses. DMA setup enables or disables output DMA, sets byte order, canvas size, offsets, and buffer mask/address registers. Capture start/stop toggles image capture enable.

## Dependencies
It depends on the register definitions in `fimc-lite-reg.h`, device state from `fimc-lite.h`, common FIMC format definitions from `fimc-core.h`, MMIO accessors, and V4L2 media-bus constants.

## Integration Points
`fimc-lite.c` calls these helpers from hardware initialization, vb2 buffer queueing, interrupt handling, reconfiguration, and stop paths. The buffer mask register is shared with the capture IRQ logic to mark queued DMA slots.

## Risks
Format fallback logs an error but still programs the first table entry if the media-bus code is unsupported. `flite_hw_set_out_order()` assumes the media-bus code matches one of the YUV entries; non-YUV callers must avoid that path or rely on controlled setup. Register writes are normally protected by the caller's spinlock rather than by this layer.

## Test/Build Signals
Build validates that register macros and structure fields stay aligned with callers. Runtime signals include successful reset, expected register dumps with debug enabled, correct frame start/end IRQs, and DMA buffer sequence masks changing as buffers are queued and completed.
