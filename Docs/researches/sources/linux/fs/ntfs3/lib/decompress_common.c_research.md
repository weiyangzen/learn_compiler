# Research: sources/linux/fs/ntfs3/lib/decompress_common.c

## Purpose
This file provides the shared Huffman decode-table builder used by the NTFS3 XPRESS and LZX decompressors. Its single substantive function converts canonical prefix-code lengths into a compact table that supports fast direct lookup and slower tree traversal for longer codewords.

## Important APIs and Data Structures
The important API is `make_huffman_decode_table()`. Inputs are a caller-provided `u16 decode_table[]`, symbol count, direct lookup bit count, per-symbol codeword lengths, maximum codeword length, and temporary `working_space[]`. The table format stores direct entries as `(length << 11) | symbol`, and stores internal tree nodes as `0xC000 | child_index`.

## Control Flow
The function counts symbols by codeword length, validates that the lengths do not oversubscribe or incompletely fill the code space except for the explicitly allowed empty-code case, sorts symbols by canonical order, fills all direct table entries for codewords no longer than `table_bits`, then allocates binary-tree nodes in the table tail for longer codewords. Empty codes zero the direct lookup table and return success.

## Dependencies
The file depends on `decompress_common.h` for types, `memset()`, and shared decompressor declarations. Callers must size `decode_table` and `working_space` according to the documented formulas and must ensure lengths are bounded by `max_codeword_len`.

## Integration Points
`xpress_decompress.c` uses this function once per XPRESS chunk after reading 512 4-bit code lengths. `lzx_decompress.c` uses it for precode, main, length, and aligned offset codes while processing LZX block headers. `read_huffsym()` in the header consumes the generated table during decompression.

## Risks
The table builder assumes caller-provided arrays are large enough. Invalid length sets must be rejected or the decoders would read nonsensical symbols. The empty-code allowance is format-specific and safe only because the table is zeroed. The packed entry format also assumes symbol values fit in 11 bits, matching the documented `num_syms <= 2048` limit.

## Test and Build Signals
Build coverage comes through `CONFIG_NTFS3_LZX_XPRESS` users and the NTFS3 library objects. Runtime signals include successful XPRESS and LZX decompression with valid codebooks, rejection of oversubscribed or incomplete codebooks, empty-code handling, and coverage of both direct table lookup and long-codeword tree traversal.
