# Research: sources/linux/lib/842/842_decompress.c

## Purpose
This file implements the software 842 decompressor exported as `sw842_decompress()`. It parses 842 template opcodes from a compressed bitstream, reconstructs literal and indexed data into an output buffer, validates the appended CRC32-BE, and reports the exact decompressed length.

## Important APIs and data structures
The public API is `int sw842_decompress(const u8 *in, unsigned int ilen, u8 *out, unsigned int *olen)`, exported with `EXPORT_SYMBOL_GPL`.

`struct sw842_param` tracks compressed input cursor, current bit offset, remaining compressed length, output cursor, output start pointer, and remaining output capacity. `decomp_ops[OPS_MAX][4]` maps normal template opcodes to four data/index/no-op operations.

Core helpers are `next_bits()` for bitstream reads, `do_data()` for literal 2/4/8-byte output, `do_index()` and `__do_index()` for history references, and `do_op()` for normal template execution. The FIFO sizes `I2_FIFO_SIZE`, `I4_FIFO_SIZE`, and `I8_FIFO_SIZE` define the rolling history windows used to resolve indexes.

## Control flow
`sw842_decompress()` initializes local state, sets `*olen` to zero, and repeatedly reads an opcode with `next_bits()`. Special opcodes copy repeats of the previous 8 bytes, write zero blocks, copy software short-data bytes, or terminate the loop. Normal opcodes dispatch through `do_op()`, which executes each operation in `decomp_ops`.

Index operations compute the indexed byte offset from the decompressed output history. When output has advanced beyond a FIFO window, `__do_index()` adjusts the offset into the current or previous ring section so the compressor's rolling index space is mirrored. After `OP_END`, the function reads the CRC bits and compares them with `crc32_be(0, out, produced_len)`.

## Dependencies
The file depends on `842.h` for format constants, operation encodings, and bit widths. It includes `842_debugfs.h` for optional counters. It uses Linux unaligned big-endian helpers, `memcpy()`, `memset()`, `crc32_be()`, module infrastructure, and kernel error codes.

## Integration points
`sources/linux/lib/842/Makefile` builds this object for `CONFIG_842_DECOMPRESS`. The top-level `lib/Makefile` descends into `lib/842/` for `CONFIG_842_DECOMPRESS`, and `lib/Kconfig` selects `CRC32` for that symbol. The compressor depends on this file's interpretation of templates, indexes, short-data, repeat, and CRC format staying in lockstep.

## Risks
The decompressor handles untrusted compressed data and must reject input overruns, output overruns, invalid opcodes, invalid indexes, missing previous data for repeats, and CRC mismatches. The short-data loop increments output without a per-byte capacity check after the initial length decode; this relies on valid short-data lengths and sufficient `p.olen`, so edits should preserve or strengthen bounds. Ring offset adjustment is subtle and can copy from future output if changed incorrectly.

## Test/build signals
Build coverage comes from `CONFIG_842_DECOMPRESS`. Useful tests include decompression of known 842 streams, compressor/decompressor round trips, malformed opcode streams, truncated input, bad CRC, bad repeat at stream start, bad history indexes, and too-small output buffers. With `template_counts=1`, debugfs counters indicate which special and normal templates were decoded.
