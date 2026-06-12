# Research: sources/linux/lib/decompress_unlzo.c

## Purpose
This file wraps LZO decompression for lzop-framed data used by kernel decompression paths. It supports memory input, streaming input, direct output, and flush callbacks.

## Important APIs/Data Structures
The main entry point is `unlzo()`, with `__decompress()` in preboot mode. `parse_header()` validates and skips the lzop header. Important constants include `lzop_magic`, `LZO_BLOCK_SIZE`, `HEADER_HAS_FILTER`, `HEADER_SIZE_MIN`, and `HEADER_SIZE_MAX`.

## Control Flow
`unlzo()` allocates or selects input and output buffers, optionally fills enough data for the maximum header, parses the lzop header, and loops over blocks. For each block it reads the uncompressed size, exits on a zero-size terminator, validates the size, reads compressed size and checksum fields, fills compressed data when needed, copies uncompressed blocks directly when source and destination sizes match, otherwise calls `lzo1x_decompress_safe()`, flushes or advances output, updates `posp`, and compacts leftover streaming data.

## Dependencies
The file depends on LZO decompression code or headers, unaligned big-endian accessors, decompressor memory helpers, and the generic decompression callback interface.

## Integration Points
`decompress.c` maps LZO magic to this decompressor when support is enabled. In preboot builds, it can include the LZO decompressor source directly and expose `__decompress()`.

## Risks
The header parser must avoid reading past incomplete input. Block size validation guards against oversized output, while `src_len <= dst_len` is required by this lzop framing path. Streaming mode uses manual byte copying to avoid `memmove()` in preboot environments, so leftover-buffer accounting is important.

## Test/Build Signals
Signals include valid lzop streams, uncompressed blocks, multi-block inputs, bad magic, truncated headers, bad block lengths, checksum-field skipping, flush failures, and both linked and `STATIC` builds.
