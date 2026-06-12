# Research: sources/linux/drivers/media/platform/verisilicon/hantro_jpeg.c

## Purpose
`hantro_jpeg.c` builds the JPEG header used by Hantro JPEG encoders and derives file-order and hardware-order quantization tables from V4L2 reference tables and the user-selected quality level.

## Important APIs/Data Structures
- Static `hantro_jpeg_header[]` is a preformatted 624-byte JFIF/JPEG header template containing SOI, APP0, DQT, SOF, DHT, COM padding, and SOS markers.
- Fixed offsets patch luma/chroma quant tables, image height/width, and Huffman tables.
- `hw_reorder[]` maps quantization coefficients to the hardware register order.
- `jpeg_scale_qp()`, `jpeg_scale_quant_table()`, and `jpeg_set_quality()` implement JPEG quality scaling and table preparation.
- `hantro_jpeg_header_assemble(struct hantro_jpeg_ctx *ctx)` is the exported function used by encoder run code.

## Control Flow
Header assembly copies the static header template into `ctx->buffer`, patches big-endian height and width fields, copies standard V4L2 Huffman tables into fixed offsets, and scales/writes luma and chroma quantization tables. It also fills `ctx->hw_luma_qtable` and `ctx->hw_chroma_qtable` in the order expected by H1 quantization registers.

## Dependencies
It depends on Linux alignment/build assertions, V4L2 JPEG reference tables, `hantro_jpeg.h`, and `hantro.h`. Compile-time assertions require the template size to equal `JPEG_HEADER_SIZE` and be 8-byte aligned.

## Integration Points
- `hantro_h1_jpeg_enc.c` calls `hantro_jpeg_header_assemble()` before starting hardware and writes the hardware quant tables into H1 registers.
- `hantro_jpeg.h` defines `struct hantro_jpeg_ctx`, `JPEG_HEADER_SIZE`, and `JPEG_QUANT_SIZE`.
- JPEG controls from `hantro_drv.c` supply `ctx->quality`.

## Risks
- Fixed offsets make the template brittle: any header layout edit must update all offset constants and assertions.
- Quality values are expected to be bounded by the control range; direct callers with zero or out-of-range values could divide by zero or produce unexpected scaling.
- The COM segment exists to align the entropy payload for hardware; removing or resizing it can break direct hardware writes.

## Test/Build Signals
- Build-time `static_assert` and `BUILD_BUG_ON` checks catch size and table-length mismatches.
- Runtime tests should inspect encoded JPEG headers for correct dimensions, Huffman tables, quant tables across quality values, and 8-byte-aligned scan payload start.
