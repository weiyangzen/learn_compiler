# Research: sources/linux/fs/ntfs3/lib/decompress_common.h

## Purpose
This header supplies shared inline primitives for XPRESS and LZX decompression: unaligned word access, repeated-byte construction, little-endian bitstream reading, literal byte/integer extraction, bitstream alignment, Huffman symbol reading, and the `make_huffman_decode_table()` declaration.

## Important APIs and Data Structures
Important definitions include `forceinline`, optional `FAST_UNALIGNED_ACCESS`, `WORDBYTES`, `copy_unaligned_word()`, `repeat_byte()`, `struct input_bitstream`, `init_input_bitstream()`, `bitstream_ensure_bits()`, `bitstream_peek_bits()`, `bitstream_remove_bits()`, `bitstream_pop_bits()`, `bitstream_read_bits()`, `bitstream_read_byte()`, `bitstream_read_u16()`, `bitstream_read_u32()`, `bitstream_read_bytes()`, `bitstream_align()`, and `read_huffsym()`.

## Control Flow
Callers initialize an `input_bitstream` over a compressed buffer, ensure bits are buffered, peek or pop high-to-low bits from little-endian 16-bit coding units, and align when a format requires literal reads. `read_huffsym()` first indexes the direct Huffman table with `table_bits`; if the entry is an internal node, it consumes one bit at a time and walks the table-stored binary tree until it reaches a symbol.

## Dependencies
The header depends on Linux string, compiler, types, slab, and unaligned-access headers. It is designed for in-kernel decompression and assumes the decode tables were built by `make_huffman_decode_table()` using the same table representation.

## Integration Points
Both `lzx_decompress.c` and `xpress_decompress.c` include this header for bitstream and Huffman decoding. The decompressor-specific code wraps `read_huffsym()` in format-specific helpers for main, length, precode, and aligned code streams. `lib.h` exposes the allocation/decompression APIs that rely on these primitives internally.

## Risks
Several helpers return zero when literal byte or integer reads run past the input end, while Huffman bit exhaustion is treated as zero-filled input; decompressor callers must still validate final match bounds and block sizes. `bitstream_ensure_bits()` is documented for `num_bits <= 16`, so larger requests would violate assumptions. The inline table walk assumes well-formed decode tables and can misdecode if a caller builds the table with mismatched parameters.

## Test and Build Signals
Build signals are successful compilation of both decompressor implementations. Runtime signals include bitstream boundary cases, unaligned compressed buffers, literal reads after alignment, Huffman fast-path symbols, long-codeword tree symbols, and invalid compressed streams that should be rejected by higher-level LZX or XPRESS validation.
