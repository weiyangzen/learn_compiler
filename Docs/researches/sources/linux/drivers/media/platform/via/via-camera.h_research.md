# Research: sources/linux/drivers/media/platform/via/via-camera.h

## Purpose
This header defines register offsets and bit fields for the VIA camera capture engine. It is a hardware contract file rather than executable code: other VIA camera driver code uses these constants to program capture control, interrupt state, scaling, video/VBI buffers, stride, and transport-stream registers.

## Important APIs/data structures
There are no functions or C data structures. The important API is the macro namespace: `VCR_INTCTRL`, `VCR_TSC`, `VCR_CAPINTC`, active/VBI range and buffer registers, `VCR_VBUF_MASK`, and `VCR_VS_*` stride/coring fields. `VCR_CI_*` covers capture enable, VIP mode, CCIR input variants, byte order, deinterlacing, filtering, signal polarity, FIFO threshold, and clock control. The comment notes that adding `0x1000` addresses the second capture engine.

## Control flow
No runtime control flow exists in the header. Consumers are expected to compose bit masks and write them to MMIO registers in their own probe, format, buffer, interrupt, and stream paths.

## Dependencies
The file depends only on C preprocessor use by a VIA media driver. It implicitly depends on the hardware register layout matching these offsets and bit definitions.

## Integration points
The constants integrate with a capture driver that owns MMIO access to the VIA capture block. Buffer address registers and stride masks integrate with DMA programming; interrupt bits integrate with interrupt handlers; capture interface bits integrate with V4L2 format and stream setup.

## Risks
Incorrect bit composition can silently misprogram byte order, polarity, or deinterlacing. The buffer mask exposes alignment assumptions (`bits 28:4`). The “second capture engine” offset convention is easy to apply inconsistently because it is documented only as a trailing comment.

## Test/build signals
Build coverage is from whichever VIA camera source includes the header. Runtime signals would come from successful capture, correct pixel ordering, stable interrupts, and DMA buffers advancing without FIFO-full or field-state errors.
