# Research: sources/linux/lib/zstd/compress/zstd_compress_literals.c

## Purpose
`zstd_compress_literals.c` implements the literal-section encoder for compressed Zstd blocks. It chooses between raw, RLE, and Huffman-compressed literal block encodings, writes the Zstd literal-section header, and manages Huffman repeat-table state between blocks.

## Important APIs/data structures
The main exported functions are `ZSTD_noCompressLiterals()`, `ZSTD_compressRleLiteralsBlock()`, and `ZSTD_compressLiterals()`. `ZSTD_compressLiterals()` consumes previous and next `ZSTD_hufCTables_t` instances, allowing the compressor to reuse a prior Huffman table or publish a newly built table. It depends on `ZSTD_strategy`, `HUF_repeat`, `SymbolEncodingType_e`, and the format constants for basic, RLE, compressed, and repeat literal sections. The private helpers `allBytesIdentical()` and `ZSTD_minLiteralsToCompress()` gate special-case RLE and small-literal bypass behavior.

## Control flow
Raw literal emission computes the shortest literal header size from `srcSize`, writes the basic literal header, and copies the literal bytes. RLE literal emission asserts that all source bytes match, writes an RLE header, and stores the single repeated byte.

`ZSTD_compressLiterals()` starts by copying `prevHuf` into `nextHuf`, so failure or bypass keeps the previous entropy state. It immediately falls back to raw literals when literal compression is disabled or the literal count is below the strategy-sensitive threshold. Otherwise it calls either `HUF_compress1X_repeat()` or `HUF_compress4X_repeat()`, preferring one stream for small inputs and for repeat-table three-byte headers. It builds Huffman flags from BMI2 support, strategy, and suspect-uncompressible sampling. If Huffman output is zero, an error, or fails `ZSTD_minGain()`, it reverts `nextHuf` and emits raw literals. A return size of `1` is interpreted as a possible single-symbol alphabet and can trigger RLE output. Successful newly compressed literals mark `nextHuf->repeatMode = HUF_repeat_check` before writing a 3-, 4-, or 5-byte compressed literal header.

## Dependencies
This file includes only `zstd_compress_literals.h`, which brings in internal Zstd compression definitions and Huffman/FSE-related types. It calls common memory helpers (`MEM_writeLE16`, `MEM_writeLE24`, `MEM_writeLE32`, `ZSTD_memcpy`), error macros, debug logging, Huffman compressors, and `ZSTD_minGain()` from `zstd_compress_internal.h`.

## Integration points
Block compression code uses this file to encode the literal section for normal compressed blocks. `zstd_compress_superblock.c` also reuses `ZSTD_noCompressLiterals()` and `ZSTD_compressRleLiteralsBlock()` for sub-block literal emission, while implementing its own using-CTable literal path. The `ZSTD_hufCTables_t` transition is part of `ZSTD_compressedBlockState_t` entropy state shared across blocks.

## Risks
Header-size calculations must match the Zstd format limits; an incorrect threshold corrupts streams. The `cLitSize == 1` path is subtle because Huffman uses that value as a single-symbol signal, but one byte can also be a real compressed size for very small inputs. `dstCapacity` is checked for compressed paths and raw emission, but RLE relies on its documented precondition and assertions. Any change to repeat-table state must preserve rollback behavior when compression is rejected.

## Test/build signals
Useful signals are kernel/lib Zstd compression build coverage, round-trip compression/decompression tests across raw, RLE, repeat-Huffman, and newly compressed Huffman literal sections, and tests with tiny literals, 1 KB and 16 KB header-boundary literals, disabled literal compression, BMI2/non-BMI2 builds, and intentionally uncompressible samples.
