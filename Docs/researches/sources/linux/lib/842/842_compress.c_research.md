# Research: sources/linux/lib/842/842_compress.c

## Purpose
This file implements the software 842 compressor exported as `sw842_compress()`. It converts an input byte buffer into the IBM 842 compressed bitstream format, including template opcodes, repeated-block encoding, short trailing data support, an end marker, CRC32-BE validation data, and final 8-byte output padding.

## Important APIs and data structures
The public API is `int sw842_compress(const u8 *in, unsigned int ilen, u8 *out, unsigned int *olen, void *wmem)`, exported with `EXPORT_SYMBOL_GPL`. The caller supplies working memory that must fit `struct sw842_param`, enforced by `BUILD_BUG_ON(sizeof(*p) > SW842_MEM_COMPRESS)`.

`struct sw842_param` stores input/output cursors, remaining lengths, current bit offset, the current 8-byte block split as 8/4/2-byte values, cached lookup indexes, and three rolling hash tables. The hash-node arrays model the 842 history windows for `I8_BITS`, `I4_BITS`, and `I2_BITS`.

`comp_ops[OPS_MAX][5]` maps compressor template candidates to four operations plus the on-wire opcode. Helpers such as `add_bits()`, `add_template()`, `add_repeat_template()`, `add_short_data_template()`, `add_zeros_template()`, and `add_end_template()` serialize the bitstream.

## Control flow
Initialization clears and seeds the three hash tables, then sets cursors and zeros `*olen` until success. If module parameter `strict` is enabled, non-8-byte input lengths are rejected instead of using the software-only short-data template.

For each full 8-byte block, `get_next_data()` loads the block in big-endian 8/4/2-byte views. The compressor detects repeats of the previous block first, emits an accumulated repeat template when needed, emits a zeros template for all-zero blocks, or calls `process_next()` to find the first matching compression template. After a template decision, `update_hashtables()` records the current block into the rolling windows.

After full blocks, any remaining 1-7 bytes are emitted through the short-data template. The stream then receives an end template, a CRC32-BE over the original input, byte alignment, and zero padding to an 8-byte compressed length.

## Dependencies
The implementation depends on `842.h` for opcodes, bit widths, constants, and memory sizing. It uses `842_debugfs.h` for optional template counters, Linux hash-table macros, unaligned big-endian load/store helpers, `crc32_be()`, module parameters, atomics, and kernel export/module infrastructure.

## Integration points
`sources/linux/lib/842/Makefile` builds this object when `CONFIG_842_COMPRESS` is enabled. The top-level `sources/linux/lib/Makefile` descends into `lib/842/` for `CONFIG_842_COMPRESS`, and `sources/linux/lib/Kconfig` makes that symbol select `CRC32`. Consumers use the exported `sw842_compress()` and must allocate `SW842_MEM_COMPRESS` bytes of work memory as defined by the shared 842 interface.

## Risks
The code is bit-position sensitive: off-by-one errors in `add_bits()` or split-write fallback paths can corrupt all following templates. The history lookup tables must be updated after each block, including repeat blocks, or indexes diverge from the decompressor's rolling history. `sw842_strict` changes interoperability behavior because short-data templates are not accepted by the hardware decompressor. Returning before setting `*olen` keeps the documented error output length at zero, so future edits should preserve that convention.

## Test/build signals
Build coverage comes from enabling `CONFIG_842_COMPRESS`, which also requires `CRC32`. Runtime validation should round-trip buffers through `sw842_compress()` and `sw842_decompress()`, including empty, sub-8-byte, non-multiple-of-8, all-zero, repeated-block, incompressible, and output-buffer-too-small cases. With `template_counts=1`, debugfs counters provide a runtime signal that each template path is exercised.
