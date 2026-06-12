# Research: sources/linux/fs/ntfs3/lib/lzx_decompress.c

## Purpose
This file implements LZX decompression for NTFS3 system-compressed files, limited to the 32 KiB window size used by Windows system compression. It decodes LZX block headers, Huffman-coded literals and matches, recent offset queues, aligned-offset blocks, uncompressed blocks, and the LZX E8 postprocessing transform.

## Important APIs and Data Structures
The public APIs are `lzx_allocate_decompressor()`, `lzx_decompress()`, and `lzx_free_decompressor()`. The private `struct lzx_decompressor` stores decode tables and codeword length arrays for main, length, aligned-offset, and precode Huffman codes, plus working space. Constants define symbol counts, block types, offset slots, maximum codeword lengths, default block size, recent offset count, and table widths.

## Control Flow
`lzx_decompress()` initializes the input bitstream, zeroes delta-coded length arrays, then loops until the output buffer is full. Each block starts with `lzx_read_block_header()`, which reads block type and size, builds Huffman tables for compressed blocks, or reads recent offsets for uncompressed blocks. Compressed blocks call `lzx_decompress_block()`, which emits literals or copies matches using decoded length and offset information. At the end, `lzx_postprocess()` reverses E8 CALL translation when the decoded stream could contain translated bytes.

## Dependencies
The file depends on `decompress_common.h` for bitstream and Huffman helpers, `lib.h` for public prototypes, kernel allocation helpers, unaligned little-endian access, and `lz_copy()` from the shared decompression support included by the header path. It relies on `make_huffman_decode_table()` for all variable Huffman codes.

## Integration Points
The NTFS3 compressed read path uses this decompressor through the declarations in `lib.h` when a file uses LZX system compression. It shares decode-table construction and bitstream semantics with XPRESS but has format-specific block and offset handling.

## Risks
Invalid block sizes, code lengths, offset slots, or matches must be rejected to avoid output overrun or copying before the output start. E8 postprocessing mutates decoded data in place and relies on carefully saved tail bytes. The implementation only supports the 32 KiB LZX window, so it is not a generic LZX decoder for other container formats.

## Test and Build Signals
Build coverage requires the NTFS3 LZX/XPRESS library objects. Runtime signals include decompression of verbatim, aligned, and uncompressed LZX blocks; recent-offset reuse; long matches; E8 postprocessing; block-size boundary cases; and invalid streams with bad Huffman tables, zero recent offsets, or out-of-range match offsets returning failure.
