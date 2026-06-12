# Research: sources/linux/lib/decompress_unlz4.c

## Purpose
This file wraps LZ4 decompression for kernel, initramfs, initrd, and preboot use. It handles the kernel LZ4 archive framing made of a magic number and length-prefixed chunks.

## Important APIs/Data Structures
The main entry is `unlz4()`, with `__decompress()` in preboot mode. Constants include `ARCHIVE_MAGICNUMBER`, `LZ4_DEFAULT_UNCOMPRESSED_CHUNK_SIZE`, and buffer sizing through `LZ4_compressBound()`. The function uses input/output pointers or `fill`/`flush` callbacks plus `posp` for consumed input tracking.

## Control Flow
`unlz4()` validates mutually exclusive input and fill modes, allocates buffers as needed, reads and validates the archive magic, then loops over chunks. It accepts repeated magic markers, reads each compressed chunk length, fills chunk data in streaming mode, decompresses with `LZ4_decompress_safe()` in linked mode or `LZ4_decompress_fast()` in preboot mode, flushes or advances output, updates `posp`, and exits successfully on empty/end conditions.

## Dependencies
The file depends on LZ4 decompression code or headers, unaligned little-endian reads, decompressor memory helpers, and the generic decompressor callback shape.

## Integration Points
`decompress.c` selects this file for LZ4 magic when enabled. Preboot architecture code can include it and use the `__decompress()` wrapper that accounts for the stored output length convention.

## Risks
The fixed uncompressed chunk size is a format assumption from the compressor side. Invalid chunk sizes, truncated streaming reads, or using both `input` and `fill` are rejected. Preboot fast decompression relies on an externally known destination length, so wrapper length handling is part of safety.

## Test/Build Signals
Signals include LZ4 streams with one and multiple chunks, repeated magic markers, invalid header tests, truncated chunks, streaming callback mode, preboot `STATIC` builds, and position accounting checks.
