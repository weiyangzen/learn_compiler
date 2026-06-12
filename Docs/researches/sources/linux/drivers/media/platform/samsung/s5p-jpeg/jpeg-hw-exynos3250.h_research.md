# Research: sources/linux/drivers/media/platform/samsung/s5p-jpeg/jpeg-hw-exynos3250.h

## Purpose
This header declares the Exynos3250-compatible JPEG hardware helper API.

## Important APIs/Data Structures
It declares helpers for reset, power, DMA issue count, clock mode, raw input/output format, Y16 mode, encode/decode mode, subsampling, DRI, quantization and Huffman table selection, image dimensions, interrupt enable/status/clear, stream bound, JPEG and image addresses, stride, crop offset, coefficients, start/restart, compressed size, decode stream sizing/scaling, and timer status.

## Control Flow
The header itself has no control flow. Its prototypes define the interface used by `jpeg-core.c` device-run and IRQ paths.

## Dependencies
It includes Linux I/O, V4L2 fourcc definitions, and `jpeg-regs.h`. It relies on `struct s5p_jpeg_addr` being visible to users through the include order used by `jpeg-core.c` and the implementation file.

## Integration Points
Implemented by `jpeg-hw-exynos3250.c` and included by `jpeg-core.c`. The prototypes are specifically used by Exynos3250 and Exynos5420 variant paths.

## Risks
The header declares `exynos3250_jpeg_outform_raw()` and `exynos3250_jpeg_set_timer_status()`, but the implementation file provides `exynos3250_jpeg_output_raw_fmt()` and no visible `set_timer_status()` implementation in the listed source. Consumers currently call the implemented names, so unused stale declarations can confuse future changes.

## Test/Build Signals
Compilation of `jpeg-core.c` and `jpeg-hw-exynos3250.c` is the main signal. Warnings or link failures would expose prototype/name mismatches if stale declarations become used.
