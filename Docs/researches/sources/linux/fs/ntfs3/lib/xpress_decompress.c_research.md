# Research: sources/linux/fs/ntfs3/lib/xpress_decompress.c

## Purpose
This file implements the Huffman variant of XPRESS decompression for NTFS3 system-compressed files. It reads a compact code-length header, builds a Huffman table, and decodes literal bytes and LZ-style matches into a caller-provided output buffer.

## Important APIs and Data Structures
The public APIs are `xpress_allocate_decompressor()`, `xpress_decompress()`, and `xpress_free_decompressor()`. The private `struct xpress_decompressor` contains one Huffman decode table, a 512-entry codeword length array, and working space for the shared table builder. Format constants define 512 symbols, 15-bit maximum codewords, minimum match length 3, and 12 direct table bits.

## Control Flow
`xpress_decompress()` first reads 512 4-bit codeword lengths from the compressed header, two lengths per byte. It builds the decode table with `make_huffman_decode_table()`, initializes a bitstream after the header, then loops until the output buffer is full. Symbols below 256 emit literals; higher symbols encode match length and log2 offset, with optional extended length bytes/words, followed by bounded `lz_copy()` from prior output.

## Dependencies
The file depends on `decompress_common.h` for bitstream reads, Huffman table construction, and LZ copying, and on `lib.h` for exported prototypes. It uses kernel heap allocation through `kmalloc_obj()` and `kfree()`.

## Integration Points
NTFS3 compressed file reads use this decompressor through the `lib.h` interface when the on-disk compression format is XPRESS. It shares common Huffman infrastructure with LZX but has a simpler single-code stream and no block header loop.

## Risks
The first 256 bytes of compressed data are mandatory code lengths; short inputs must be rejected. Match offset and length validation protects against reading before `out_begin` or writing past `out_end`. Extended length decoding reads literal bytes/words from the bitstream, so malformed inputs that exhaust the stream must still fail through later bounds checks rather than producing trusted output.

## Test and Build Signals
Build signals are successful NTFS3 library compilation with the shared decompression code. Runtime signals include known-good XPRESS compressed samples, literals-only and match-heavy streams, extended-length matches, exact output-size completion, short headers, invalid Huffman tables, and out-of-range match offsets returning failure.
