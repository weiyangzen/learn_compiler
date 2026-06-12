# Research: sources/linux/lib/zstd/compress/zstd_compress_superblock.c

## Purpose
`zstd_compress_superblock.c` implements target-compressed-block-size support. It takes one already parsed block, builds entropy statistics once for the full "superblock", then splits it into multiple compressed Zstd blocks that share entropy tables where possible.

## Important APIs/data structures
The exported entry point is `ZSTD_compressSuperBlock()`. Important local helpers include `ZSTD_compressSubBlock_literal()`, `ZSTD_compressSubBlock_sequences()`, `ZSTD_compressSubBlock()`, size-estimation helpers, `sizeBlockSequences()`, and `ZSTD_compressSubBlock_multi()`. It uses `SeqStore_t`, `SeqDef`, `ZSTD_entropyCTables_t`, `ZSTD_entropyCTablesMetadata_t`, `ZSTD_hufCTablesMetadata_t`, `ZSTD_fseCTablesMetadata_t`, `ZSTD_CCtx_params`, and `ZSTD_compressedBlockState_t`.

## Control flow
`ZSTD_compressSuperBlock()` first calls `ZSTD_buildBlockEntropyStats()` to populate next entropy tables and metadata for the whole block. It then delegates to `ZSTD_compressSubBlock_multi()`.

The multi-sub-block path derives sequence, literal, code-table, and input pointers from `SeqStore_t`. It estimates full-block compressed size, computes average literal and sequence costs, derives a target number of sub-blocks from `targetCBlockSize`, and uses `sizeBlockSequences()` to choose boundaries. Each non-final candidate sub-block is compressed only if its compressed size is smaller than its decompressed size; otherwise it is coalesced with later input. The final sub-block is compressed if beneficial, and any remaining uncompressed tail is emitted with `ZSTD_noCompressBlock()`.

Literal sub-block compression uses raw or RLE modes directly when metadata requires them. For compressed or repeat Huffman tables, it optionally writes the Huffman table description, compresses with a provided CTable, and falls back to raw if output expands beyond acceptable bounds. Sequence sub-block compression writes the sequence count, table-mode byte, optional FSE table headers, and calls `ZSTD_encodeSequences()`. It contains compatibility guards for old decoders that mishandled tiny FSE table/body buffers.

## Dependencies
This file includes `zstd_compress_superblock.h`, common internal definitions, `hist.h`, `zstd_compress_internal.h`, `zstd_compress_sequences.h`, and `zstd_compress_literals.h`. It relies on Huffman using-CTable compressors, histogram counting, FSE cost helpers, block header constants, `ZSTD_getSequenceLength()`, `ZSTD_updateRep()`, and `ZSTD_noCompressBlock()`.

## Integration points
It integrates with the main compression context through `ZSTD_CCtx`: `seqStore`, previous and next block states, applied parameters, BMI2 flag, and temporary workspace. It consumes the sequences produced by match finders and the code tables produced by sequence coding. It updates entropy-state behavior by ensuring literal and sequence entropy tables are actually written when the selected metadata requires them.

## Risks
The splitting heuristic is approximate; poor estimates can coalesce too much or emit an uncompressed fallback. Entropy tables are shared across sub-blocks, so failing to write a required table invalidates repeat-mode sub-blocks and forces fallback. The code must preserve repcode history when skipping compressed sequences and emitting an uncompressed tail. Header-size guesses for Huffman literals can force raw fallback when table descriptions make the compressed size cross a header threshold. Compatibility conditions for older decoders are intentionally conservative and should not be removed without format testing.

## Test/build signals
Useful tests include compression with `targetCBlockSize` enabled across highly compressible, incompressible, and mixed data; blocks with no sequences; blocks with long literal or match lengths; old-decoder compatibility fixtures for tiny FSE headers; and verification that decompressed output and final repcode state match single-block compression semantics. Build signals include successful compilation with and without BMI2 paths and fuzzing of sub-block boundary choices.
