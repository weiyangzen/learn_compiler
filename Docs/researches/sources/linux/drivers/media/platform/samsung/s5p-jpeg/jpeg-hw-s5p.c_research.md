# Research: sources/linux/drivers/media/platform/samsung/s5p-jpeg/jpeg-hw-s5p.c

## Purpose
This file implements the original S5P JPEG register interface for encode/decode setup and interrupt status handling.

## Important APIs/Data Structures
The helper API covers reset, power, raw input mode, process mode, subsampling mode/readback, restart interval, quantization and Huffman table selection, image dimensions, decode interrupts, timer status clear/read, encode stream-bound interrupt, raw output format, JPEG/raw image base addresses, color conversion coefficients, start, result/stream status, interrupt clear, and compressed-size readback.

## Control Flow
`s5p_jpeg_device_run()` in `jpeg-core.c` resets/powers the IP, sets encode or decode mode, programs raw format and subsampling, writes dimensions and addresses, sets stream bound, writes conversion matrix and table selections for encode, or enables decode interrupts and output format for decode, then starts the IP. `s5p_jpeg_irq()` uses the status helpers to decide buffer state, clear conditions, update payload, and finish the job.

## Dependencies
It depends on `jpeg-core.h` mode constants, `jpeg-regs.h` S5P register macros, `jpeg-hw-s5p.h` constants, V4L2 subsampling definitions, and MMIO primitives.

## Integration Points
The S5P variant record in `jpeg-core.c` selects `s5p_jpeg_m2m_ops` and `s5p_jpeg_irq()`, which call these helpers directly.

## Risks
`s5p_jpeg_reset()` polls without a bounded timeout in this file, so hardware that never clears reset can hang the caller. S5P supports a narrower raw format/subsampling set than newer variants, and unsupported modes fall back to default 565/422 behavior.

## Test/Build Signals
Build linkage with `jpeg-core.c` validates the API. Runtime signals include completed S5P encode/decode jobs, proper timeout/stream-too-large error reporting, and nonzero compressed payload from the three-byte count registers.
