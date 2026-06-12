# Research: sources/linux/lib/decompress_unzstd.c

## Purpose
This file wraps Zstandard decompression for kernel and preboot decompression paths. It documents and enforces in-place decompression safety assumptions and supports both single-buffer and streaming modes.

## Important APIs/Data Structures
The central helper is `__unzstd()`. Linked builds expose `unzstd()`, while preboot builds expose `__decompress()`. Supporting routines include `handle_zstd_error()` and `decompress_single()`. The code uses `zstd_in_buffer`, `zstd_out_buffer`, `zstd_frame_header`, `zstd_dctx`, and `zstd_dstream`, with limits such as `ZSTD_WINDOWSIZE_MAX` and `ZSTD_IOBUF_SIZE`.

## Control Flow
`__unzstd()` normalizes an unspecified output length, takes a fast path through `decompress_single()` when both input and output are contiguous, otherwise allocates input/output buffers as needed, reads enough data for the frame header, validates the window size, allocates a dstream workspace sized to that window, and loops refilling input, calling `zstd_decompress_stream()`, and flushing output. It tracks consumed input through `in_pos`, frees allocated buffers and workspace, and returns 0 on a completed frame.

## Dependencies
The file depends on kernel zstd APIs or included preboot zstd/xxhash sources, decompressor memory helpers, kernel integer helpers, and the generic callback interface.

## Integration Points
`decompress.c` selects `unzstd()` for zstd magic when enabled. Preboot users include this file with `STATIC`, which switches symbol exposure to `__decompress()` and disables exports from included support sources.

## Risks
Window-size validation is critical because streaming decompression allocates workspace based on the frame. Single-call mode first finds the compressed frame size to tolerate trailing bytes. In-place decompression safety depends on the documented margin formula and compressor block-size assumptions. Callback mode must treat negative fill returns and short flushes as fatal.

## Test/Build Signals
Signals include single-buffer zstd streams, streaming callback mode, frames with trailing bytes, truncated headers, too-large window sizes, checksum/corruption failures, in-place boot decompression scenarios, and both linked and preboot builds.
