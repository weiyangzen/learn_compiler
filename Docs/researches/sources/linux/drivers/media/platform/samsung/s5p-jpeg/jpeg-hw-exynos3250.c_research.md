# Research: sources/linux/drivers/media/platform/samsung/s5p-jpeg/jpeg-hw-exynos3250.c

## Purpose
This file implements the Exynos3250/compatible JPEG register interface used by the core driver for Exynos3250 and Exynos5420-style variants.

## Important APIs/Data Structures
The API includes reset/power/clock/DMA setup, raw input/output format programming, encode/decode mode, subsampling, DRI, quantization/Huffman table selection, dimensions, interrupts, stream bounds, image/JPEG base addresses, strides, crop offsets, conversion coefficients, start/restart, status clear/read, compressed size, decode stream size, scaling ratio, and timer helpers.

## Control Flow
`exynos3250_jpeg_device_run()` in `jpeg-core.c` calls reset, DMA issue setup, power/clock configuration, mode setup, then either encode-specific raw format/table/dimension/address/stream-bound programming or decode-specific address/stride/offset/scaling/output-format programming. It enables interrupts, programs coefficients and timer, clears `irq_status`, and starts hardware. The IRQ handler uses status, clear, compressed-size, timer, and restart helpers.

## Dependencies
It depends on `jpeg-core.h` mode/address definitions, `jpeg-regs.h` register macros, V4L2 fourcc/subsampling values, `readl`/`writel`, delay/polling, and CPU relax primitives.

## Integration Points
The core selects this helper set through `exynos3250_jpeg_m2m_ops` and `exynos3250_jpeg_irq()` for Exynos3250/5420-compatible variants. It also shares generic S5P quantization/Huffman table writer functions from the core.

## Risks
Reset polls hardware readiness with fixed retry counts. Format switch statements silently leave register fields unchanged or zero for unsupported formats. Stride/offset calculations must match plane layout and crop constraints from `jpeg-core.c`. Timer and multi-stage interrupt handling are required to avoid hanging jobs.

## Test/Build Signals
Build verifies exported helper references. Runtime signals include reset completion, successful encode/decode IRQs, header interrupt restart during decode, timer timeout handling, compressed-size reporting, and correct planar/packed output addressing.
