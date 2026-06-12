# Research: sources/linux/lib/zstd/decompress/zstd_decompress_block.c

## Purpose

`zstd_decompress_block.c` implements decompression of a single compressed Zstandard block. It parses block and literal headers, rebuilds Huffman/FSE decoding tables, decodes literal/match sequences, copies matches from the active prefix or external dictionary, and updates repeat-offset and output-continuity state in `ZSTD_DCtx`.

## Important APIs and Data Structures

- Public/internal entry points include `ZSTD_getcBlockSize()`, `ZSTD_decodeSeqHeaders()`, `ZSTD_buildFSETable()`, `ZSTD_decompressBlock_internal()`, `ZSTD_checkContinuity()`, `ZSTD_decompressBlock_deprecated()`, and `ZSTD_decompressBlock()`.
- Literal handling uses `ZSTD_decodeLiteralsBlock()`, `ZSTD_allocateLiteralsBuffer()`, `dctx->litPtr`, `dctx->litSize`, `dctx->litBuffer`, `dctx->litBufferEnd`, and `ZSTD_litLocation_e`.
- Sequence state is represented by local `seq_t`, `ZSTD_fseState`, and `seqState_t`, with repeat offsets held in `seqState.prevOffset[]` and copied back to `dctx->entropy.rep[]`.
- Default decoding tables `LL_defaultDTable`, `OF_defaultDTable`, and `ML_defaultDTable` cover basic FSE distributions; dynamic tables are written into `dctx->entropy`.
- Copy helpers include `ZSTD_overlapCopy8()`, `ZSTD_safecopy()`, `ZSTD_safecopyDstBeforeSrc()`, `ZSTD_execSequence*()`, and split-literal variants.
- Runtime dispatch can choose regular, split-literal, long-offset/prefetch, and BMI2-specialized sequence decoders.

## Control Flow

Block decompression begins with `ZSTD_decompressBlock_internal()`, which rejects compressed input larger than the active maximum block size. It decodes the literals section first, storing literals either by direct reference, in extra scratch storage, in the destination buffer, or split between destination and `litExtraBuffer`.

After literals, `ZSTD_decodeSeqHeaders()` parses the sequence count and symbol encoding mode byte. It builds or selects the literal-length, offset, and match-length FSE tables via `ZSTD_buildSeqTable()` and `ZSTD_buildFSETable()`. The block decoder then estimates whether long-offset handling or the prefetch decoder is useful, clears `ddictIsCold`, and dispatches to a sequence body.

The sequence bodies initialize bitstream/FSE state, repeatedly call `ZSTD_decodeSequence()`, and regenerate output by copying literals followed by match bytes. Final literal tails are copied after all sequences. The deprecated/public block wrapper checks destination continuity before decompression and advances `previousDstEnd` after success.

## Dependencies

This file depends on Zstd common helpers for memory operations, bitstreams, FSE, Huffman decoding, error handling, CPU BMI2 detection, low-level endian reads, and constants from `zstd_internal.h`. It also consumes `ZSTD_DCtx` and entropy/table definitions from `zstd_decompress_internal.h`, dictionary state from `zstd_ddict.h`, and declarations from `zstd_decompress_block.h`.

## Integration Points

The frame and streaming decompressor call `ZSTD_decompressBlock_internal()` after reading a compressed block header. `ZSTD_getcBlockSize()` is shared with code that parses block headers. Dictionary initialization and repeated blocks depend on preserved `litEntropy`, `fseEntropy`, `HUFptr`, FSE table pointers, and repeat offsets in the decompression context. Kernel boot decompression can include this file through `decompress_sources.h`.

## Risks

Most risk is in bounds and overlap handling: literal buffers may overlap destination storage, match offsets may refer into an external dictionary, and wildcopy helpers intentionally read or write past tight ends under controlled preconditions. Incorrect sequence table validation can turn corrupted input into out-of-bounds table lookups. Repeat-offset updates must follow Zstd semantics exactly. The runtime dispatch paths must stay behaviorally equivalent across BMI2, long-offset, short-offset, and split-literal decoders.

## Test and Build Signals

Build signals include successful compilation with and without `DYNAMIC_BMI2`, Huffman assembly disabled, and force-short/force-long sequence decoder macros. Runtime signals include valid decompression of blocks using raw/basic/RLE/compressed literals, repeat and compressed FSE tables, dictionaries, split literal buffers, long offsets on 32-bit builds, and corrupted-input rejection through `ZSTD_isError()` results rather than memory faults.
