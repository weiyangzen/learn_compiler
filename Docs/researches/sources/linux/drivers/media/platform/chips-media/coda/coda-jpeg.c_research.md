# Research: sources/linux/drivers/media/platform/chips-media/coda/coda-jpeg.c

## Purpose

`coda-jpeg.c` implements JPEG support for the CODA driver, especially the direct CODA9 JPEG engine path. It provides JPEG marker validation, header parsing, quantization/Huffman table management, hardware table programming, JPEG header generation for encoder output, quality scaling, CODA9 JPEG encode/decode context ops, and the CODA9 JPEG IRQ handler.

## Important APIs/Data Structures

- Marker constants (`SOI_MARKER`, `DQT_MARKER`, `DHT_MARKER`, `SOF_MARKER`, `SOS_MARKER`, `EOI_MARKER`, and others) define the baseline JPEG structures handled here.
- `enum CODA9_JPEG_FORMAT_*`, `width_align[]`, `height_align[]`, `bus_req_num[]`, and `mcu_info[]` encode CODA9 chroma-format, alignment, bus, and MCU register choices.
- `struct coda_huff_tab` stores parsed decoder Huffman tables plus generated min/max/pointer decode lookup tables.
- Static default Huffman and quantization tables provide standard encoder defaults and decoder fallbacks.
- Public helpers:
  - `coda_jpeg_check_buffer()` validates SOI and trims trailing bytes after EOI.
  - `coda_jpeg_decode_header()` parses a source JPEG and updates context restart interval, quant tables, Huffman tables, entropy-coded segment offset, and chroma subsampling.
  - `coda_jpeg_write_tables()` writes default BIT JPEG tables into parameter memory.
  - `coda_set_jpeg_compression_quality()` scales context quantization tables.
- Direct CODA9 operation tables: `coda9_jpeg_encode_ops` and `coda9_jpeg_decode_ops`.
- `coda9_jpeg_irq_handler()` acknowledges JPEG engine status and completes the active context.

## Control Flow

The generic JPEG validation helper checks the first word for SOI and scans backward up to 32 bytes for EOI, trimming payload length if trailing bytes exist. Header decode uses `v4l2_jpeg_parse_header()`, validates dimensions against the selected codec and source format, installs up to three 8-bit quantization tables, validates four Huffman tables, copies them into `ctx->params.jpeg_huff_tab`, generates decoder min/max/pointer tables, records scan table selectors, saves ECS offset, and accepts only 4:2:0 or 4:2:2 subsampling.

For direct CODA9 encoding, `coda9_jpeg_start_encoding()` builds Huffman encode lookup data and allocates/scales luma/chroma quant tables. `coda9_jpeg_prepare_encode()` assigns sequences, writes a JPEG header into the destination buffer, configures BBC/GBU output stream registers after that header, programs picture control, restart interval, bus/op info, Huffman and quant tables, rotation, MCU info, GDI base addresses, and starts the JPEG picture engine. `coda9_jpeg_finish_encode()` reads the BBC write pointer to set payload length, checks error macroblocks, flushes BBC, copies metadata and LAST/KEYFRAME flags, completes buffers, and resets the hardware to avoid encoder/decoder context switch hangs.

For direct CODA9 decoding, `coda9_jpeg_start_decoding()` installs default quant-table indices and fallback tables. `coda9_jpeg_prepare_decode()` computes scaling mode, validates/parses the source JPEG header, sets aligned picture size, writes Huffman selector bits, optional user Huffman tables, quant tables, BBC/GBU input state from `ctx->jpeg_ecs_offset`, reset/DPCM registers, GDI destination base addresses, and starts the engine. `coda9_jpeg_finish_decode()` reports error macroblocks, flushes BBC, returns source/destination buffers with copied metadata and LAST/KEYFRAME flags, sets capture payload to destination `sizeimage`, and resets hardware.

The IRQ handler reads and clears `CODA9_REG_JPEG_PIC_STATUS`, logs overflow/BBC/error status and detailed error-MB data, fetches the current mem2mem context, and completes its run.

## Dependencies

The file depends on V4L2 JPEG parsing helpers, V4L2 mem2mem/file-handle APIs, videobuf2 DMA-contig/core APIs, unaligned big-endian helpers, IRQ, slab allocation, byte swapping, and `trace.h`. It uses shared CODA context/register helpers from `coda.h` and `coda-common.c`, and GDI programming from `coda-gdi.c`.

## Integration Points

`coda-common.c` selects direct CODA9 JPEG video devices whose ops point to `coda9_jpeg_encode_ops` or `coda9_jpeg_decode_ops`; older BIT JPEG devices instead use `coda_bit_*` ops plus `coda_jpeg_write_tables()` and `coda_jpeg_check_buffer()`. `coda-common.c` also calls `coda_jpeg_decode_header()` during streamon to infer capture chroma subsampling and uses `coda_set_jpeg_compression_quality()` from the JPEG quality control. `coda-bit.c` uses JPEG validation for ringbuffer input and uses JPEG table writing for BIT JPEG encode.

## Risks

- Header parsing accepts only three-component 4:2:0/4:2:2 JPEGs for decode; unsupported subsampling or malformed tables must fail cleanly.
- Quantization table pointers can reference static defaults or allocated buffers; release code must avoid freeing static tables.
- BBC/GBU setup uses page/word/bit pointer arithmetic from ECS offset; off-by-one errors can desynchronize entropy decoding.
- Direct JPEG encode/decode resets hardware after every run to work around context-switch hangups; removing this can reintroduce hangs.
- Encode header generation pads only to an 8-byte boundary and assumes enough destination buffer space for tables and markers.

## Test/Build Signals

Build signals include successful compilation with `CONFIG_V4L2_JPEG_HELPER`-style parser availability and CODA9 JPEG register definitions. Runtime signals include SOI/EOI validation rejecting bad JPEGs, correct decoded dimensions/subsampling, JPEG encode outputs with valid markers/tables and payload length from BBC write pointer, quality control visibly changing quant tables, scaling modes producing expected reduced output sizes, and JPEG IRQ completion without overflow/BBC interrupt errors for valid buffers.
