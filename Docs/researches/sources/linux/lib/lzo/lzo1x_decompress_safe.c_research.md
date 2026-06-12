# Research: sources/linux/lib/lzo/lzo1x_decompress_safe.c

## Purpose

This file implements the safe LZO1X decompressor for the kernel. It expands classic LZO1X and versioned LZO-RLE streams while checking input bounds, output bounds, and lookbehind validity.

## Important APIs and Data Structures

- Exported API: `lzo1x_decompress_safe(const unsigned char *in, size_t in_len, unsigned char *out, size_t *out_len)`.
- Safety macros: `HAVE_IP`, `HAVE_OP`, `NEED_IP`, `NEED_OP`, and `TEST_LB` guard input consumption, output writes, and match references.
- State variables: `state` tracks the number of literal bytes following a match, `next` carries the next inline literal count, and `bitstream_version` enables RLE zero-run decoding.
- Overflow guard: `MAX_255_COUNT` bounds extended-length decoding loops that accumulate repeated 255 bytes.

## Control Flow

The function initializes input and output cursors, detects an optional version prefix when the first byte is `17`, and handles an initial literal run if present. The main loop reads an instruction byte and dispatches by range: literal run, short match after prior state, M2 match, M3 match, M4 match, or versioned zero-run marker. Extended lengths are decoded by consuming zero extension bytes plus a final byte, with `MAX_255_COUNT` protecting integer arithmetic.

After computing a match position and length, `TEST_LB()` validates lookbehind, then the decoder copies from prior output using fast unaligned copies when the match distance is at least eight and enough room remains. It then copies any inline literal bytes indicated by `next`. A special M4 EOF marker with `m_pos == op` exits the loop and returns success or a specific input-consumption status.

## Dependencies

The file depends on `<linux/unaligned.h>`, `<linux/lzo.h>`, and `lzodefs.h`; when not built with `STATIC`, it also includes kernel module and kernel headers. It uses LZO error codes, copy macros, marker constants, match length and distance constants, and zero-run constants. It uses `memset()` for RLE zero-run output.

## Integration Points

The decompressor consumes streams produced by `lzo1x_compress.c` and its safe included variant. It exports `lzo1x_decompress_safe` as a GPL symbol for kernel callers. Its handling of bitstream version `17` is the decode side of `lzorle1x_1_compress()` and `lzorle1x_1_compress_safe()`.

## Risks

The decoder processes untrusted compressed input and therefore must preserve every `NEED_IP`, `NEED_OP`, and `TEST_LB` check. Extended-length loops can otherwise overflow `size_t`, which is why `MAX_255_COUNT` is central. Fast copy paths can over-copy within proven slack; changing guard sizes can create output corruption. RLE marker recognition shares encoding space with M4 instructions, so the bitstream version and marker checks must remain aligned with the compressor.

## Test and Build Signals

Build signals are the exported `lzo1x_decompress_safe` symbol and `MODULE_DESCRIPTION("LZO1X Decompressor")` when not compiled with `STATIC`. Runtime tests should include valid round trips from normal and safe compressors, RLE zero-run streams, truncated input returning `LZO_E_INPUT_OVERRUN`, undersized output returning `LZO_E_OUTPUT_OVERRUN`, invalid lookbehind returning `LZO_E_LOOKBEHIND_OVERRUN`, streams with trailing bytes returning `LZO_E_INPUT_NOT_CONSUMED`, and extended-length overflow attempts returning `LZO_E_ERROR`.
