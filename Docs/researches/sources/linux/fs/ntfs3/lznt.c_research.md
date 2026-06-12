# Research: sources/linux/fs/ntfs3/lznt.c

## Purpose
This file implements NTFS LZNT1-style compression and decompression for compressed NTFS data units. It can compress chunks using either a hash-based standard search or an exhaustive best search, and it can decompress chunked LZNT streams back into uncompressed buffers.

## Important APIs and Data Structures
Public APIs include `get_lznt_ctx()`, `compress_lznt()`, and `decompress_lznt()`. Private structures include `struct lznt_hash` for two cached match positions per hash bucket and `struct lznt` for chunk boundaries, best-match state, maximum match length, compression mode, and the optional hash table. Constants define 4 KiB chunk size, zero-buffer signaling, match length tables, and offset tables.

## Control Flow
Compression processes the input in 4 KiB chunks. For each chunk, `compress_chunk()` emits control bytes containing eight literal-or-pair decisions, searches for a match using either `longest_match_std()` or `longest_match_best()`, encodes matches with `make_pair()`, and falls back to an uncompressed chunk when compression would not fit. Decompression reads chunk headers, distinguishes compressed from raw chunks, expands control-byte groups with `decompress_chunk()`, resolves encoded offset/length pairs with `parse_pair()`, copies from prior output, and zero-fills missing tail space between short chunks.

## Dependencies
The file depends on NTFS3 debug/common headers for allocation and pointer helpers, Linux kernel allocation/string/types headers, and little-endian byte handling done manually for chunk headers and pairs. It is separate from the XPRESS/LZX library and does not use the shared Huffman infrastructure.

## Integration Points
NTFS3 compressed attribute handling uses this file for classic NTFS compression rather than WOF system compression. Compression is used when writing compressed NTFS data, and decompression is used when reading LZNT-compressed file chunks.

## Risks
Compressed chunk parsing is pointer-bound sensitive: malformed control bytes, short pair data, invalid offsets, or excessive output must return errors. Compression can return the uncompressed input size as a signal that compression was ineffective or output space was too small, and it returns zero for all-zero input, so callers must interpret these cases correctly. Best compression is CPU-expensive because it scans the whole prior chunk.

## Test and Build Signals
Build coverage requires NTFS3 compressed-file support. Runtime signals include compress/decompress round trips for zeros, literals, repeated patterns, incompressible chunks, multi-chunk streams, chunk-header terminators, partial final chunks, invalid offsets, short compressed buffers, and both standard and best compression contexts.
