# Research: sources/linux/drivers/media/platform/samsung/s5p-jpeg/jpeg-hw-exynos4.c

## Purpose
This file implements the Exynos4x12/Exynos5433 JPEG register interface used by the common JPEG core.

## Important APIs/Data Structures
The API includes software reset, encode/decode mode, image raw format mapping, encoded JPEG subsampling/output format, interrupt enable/status, Huffman-table enable, system interrupt enable, stream and frame buffer address programming, image size, encode table selection, decode table/component selection, Huffman count, stream size, decode bitstream size, and decoded frame format readback.

## Control Flow
`exynos4_jpeg_device_run()` resets the IP and then programs either encode or decode. Encode enables interrupts and Huffman tables, writes default Huffman/quantization data from core helpers, selects tables, sets image size, input and output formats, addresses, and Huffman count. Decode sets addresses, optionally parses and programs JPEG-provided tables for Exynos5433, sets output format/size, and writes bitstream size. Finally the core enables system interrupt and starts encode/decode mode.

## Dependencies
It depends on `jpeg-core.h`, `jpeg-hw-exynos4.h`, `jpeg-regs.h`, V4L2 pixel formats, delays, and MMIO primitives. It distinguishes Exynos4 and Exynos5433 register encodings with a `version` argument.

## Integration Points
`jpeg-core.c` uses these helpers for Exynos4, Exynos4212, and Exynos5433 variants. The core also uses status and stream-size helpers in `exynos4_jpeg_irq()`.

## Risks
Format mapping differs between Exynos4 and Exynos5433 chroma swap fields, so version selection must be correct. Decode table selection accumulates bits in `EXYNOS4_TBL_SEL_REG`; callers must reset before programming. Unsupported formats fall through without an explicit error.

## Test/Build Signals
Build linkage verifies the helper API. Runtime signals are successful Exynos4/5433 encode/decode jobs, correct IRQ status classification, valid payload size from `EXYNOS4_BITSTREAM_SIZE_REG`, and correct decoded subsampling readback for Exynos4.
