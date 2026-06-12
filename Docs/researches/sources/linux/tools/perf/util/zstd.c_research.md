# Research: sources/linux/tools/perf/util/zstd.c

## Purpose

`zstd.c` implements streaming zstd compression and decompression helpers for perf's record-oriented compression layer.

## Important APIs and Data Structures

The exported functions are `zstd_init()`, `zstd_fini()`, `zstd_compress_stream_to_records()`, and `zstd_decompress_stream()`. They operate on `struct zstd_data`, `ZSTD_CStream`, `ZSTD_DStream`, `ZSTD_inBuffer`, and `ZSTD_outBuffer`; compression delegates record header sizing/updating to a caller-supplied `process_header()` callback.

## Control Flow

Initialization stores the compression level and clears stream pointers. Compression lazily creates and initializes a C stream, reserves header space, compresses up to `max_record_size`, flushes, fixes the header with the compressed size, and advances through the input. Decompression lazily creates a D stream and feeds input until consumed or an error occurs.

## Dependencies

It depends on libzstd declarations exposed through `util/compress.h` and on perf's `pr_err()` diagnostics from `util/debug.h`.

## Integration Points

The code is used by perf data paths that split compressed output into records while preserving perf-specific record headers.

## Risks

On compression error it copies the original source into `dst` and returns `src_size`, which assumes the caller has adequate destination space and can interpret uncompressed fallback records. Pointer arithmetic is performed on `void *`, relying on compiler extensions used by the tools build.

## Test and Build Signals

Signals include clean builds with zstd enabled, valid compressed records respecting `max_record_size`, successful decompression back to original payloads, and leak-free `zstd_fini()` cleanup.
