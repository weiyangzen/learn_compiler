# Research: sources/linux/drivers/media/platform/samsung/s5p-jpeg/jpeg-hw-exynos4.h

## Purpose
This header declares the Exynos4/Exynos5433 JPEG hardware helper interface.

## Important APIs/Data Structures
It declares reset, mode, raw image format, encoded output format, interrupt, Huffman table, system interrupt, stream/frame address, image size, encode table, decode component/table selection, encode Huffman count, decode bitstream size, stream-size readback, and frame-format readback helpers.

## Control Flow
There is no executable control flow. The prototypes are consumed by the Exynos4-family `device_run` and IRQ paths in `jpeg-core.c`.

## Dependencies
It relies on MMIO pointer types, `struct s5p_jpeg_addr`, and `enum exynos4_jpeg_img_quality_level` from the including context, plus register definitions in the implementation file.

## Integration Points
Implemented by `jpeg-hw-exynos4.c`, included by `jpeg-core.c`, and selected through Exynos4/5433 variant records.

## Risks
The header declares `exynos4_jpeg_set_enc_tbl()`, but no implementation appears in the listed Exynos4 hardware source and the core does not call it. That stale prototype is a maintenance risk if future code tries to use it.

## Test/Build Signals
The current build validates all used prototypes by compiling and linking `jpeg-core.o` with `jpeg-hw-exynos4.o`. Future use of undeclared or unimplemented helpers would show up as compile or link errors.
