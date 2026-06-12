# Research: sources/linux/lib/zstd/decompress/zstd_decompress.c

## Purpose

`zstd_decompress.c` is the main Zstandard frame decompression driver. It manages decompression contexts and streams, parses frame and block headers, handles skippable frames, loads dictionaries and digested dictionaries, dispatches block payloads to the block decompressor, validates frame checksums, and provides size-query helpers.

## Important APIs and Data Structures

- Context lifecycle APIs include `ZSTD_createDCtx()`, `ZSTD_createDCtx_advanced()`, `ZSTD_initStaticDCtx()`, `ZSTD_freeDCtx()`, `ZSTD_sizeof_DCtx()`, and `ZSTD_estimateDCtxSize()`.
- Frame helpers include `ZSTD_isFrame()`, `ZSTD_isSkippableFrame()`, `ZSTD_frameHeaderSize()`, `ZSTD_getFrameHeader_advanced()`, `ZSTD_getFrameContentSize()`, `ZSTD_findDecompressedSize()`, `ZSTD_findFrameCompressedSize()`, `ZSTD_decompressBound()`, and `ZSTD_decompressionMargin()`.
- One-shot decompression APIs include `ZSTD_decompress()`, `ZSTD_decompressDCtx()`, `ZSTD_decompress_usingDict()`, and `ZSTD_decompress_usingDDict()`.
- Bufferless streaming APIs include `ZSTD_decompressBegin()`, `ZSTD_decompressBegin_usingDict()`, `ZSTD_decompressBegin_usingDDict()`, `ZSTD_nextSrcSizeToDecompress()`, `ZSTD_nextInputType()`, and `ZSTD_decompressContinue()`.
- Buffered stream APIs include `ZSTD_createDStream()`, `ZSTD_initDStream()`, `ZSTD_initDStream_usingDict()`, `ZSTD_initDStream_usingDDict()`, `ZSTD_resetDStream()`, `ZSTD_decompressStream()`, and `ZSTD_decompressStream_simpleArgs()`.
- Dictionary APIs include `ZSTD_loadDEntropy()`, `ZSTD_DCtx_loadDictionary_advanced()`, `ZSTD_DCtx_refPrefix_advanced()`, `ZSTD_DCtx_refDDict()`, `ZSTD_getDictID_fromDict()`, and `ZSTD_getDictID_fromFrame()`.
- `ZSTD_DDictHashSet` support functions manage multiple referenced DDicts by dict ID using open addressing.
- State fields in `ZSTD_DCtx` drive frame stages (`ZSTDds_*`), stream stages (`zdss_*`), dictionary references, entropy table pointers, checksum state, input/output buffers, and output-buffer stability checks.

## Control Flow

Context creation initializes allocator state, dictionary pointers, streaming stages, default parameters, and optional BMI2 support. Freeing clears local dictionaries, input/output buffers, and any multiple-DDict hash set before releasing the context.

Frame-header parsing starts with `ZSTD_getFrameHeader_advanced()`. It validates magic numbers, recognizes skippable frames, computes variable header length from descriptor bits, extracts window size, frame content size, dictionary ID, checksum flag, and block size maximum. `ZSTD_decodeFrameHeader()` stores these fields in the context, selects a DDict from the hash set when enabled, checks dictionary ID compatibility, and initializes checksum state.

One-shot decompression flows through `ZSTD_decompressMultiFrame()`. It skips skippable frames, initializes dictionary state for each real frame, checks output/input continuity, and calls `ZSTD_decompressFrame()`. `ZSTD_decompressFrame()` parses the frame header, then loops over block headers. Compressed blocks go to `ZSTD_decompressBlock_internal()`, raw blocks use `ZSTD_copyRawBlock()`, and RLE blocks use `ZSTD_setRleBlock()`. After the last block, it verifies frame content size and optional checksum, updates source pointers, and returns bytes produced.

Bufferless streaming uses `ZSTD_decompressContinue()`, which expects exactly the next input size unless raw-block partial streaming is possible. Its internal stage machine reads frame-header size, completes frame headers, reads block headers, decompresses regular or last blocks, verifies checksums, and skips skippable-frame payloads.

Buffered streaming uses `ZSTD_decompressStream()`. Its outer `zdss_*` state machine loads partial headers, opportunistically switches to one-shot decompression when the full frame and output space are available, allocates or resizes input/output buffers based on frame window and block size, reads or buffers input chunks, flushes buffered output, enforces no-forward-progress limits, and returns a next-input-size hint.

Dictionary loading starts either by directly referencing content or by parsing a Zstd dictionary. `ZSTD_loadDEntropy()` reads the dictionary magic and ID, builds the Huffman table, reads FSE normalized counts for offset/match-length/literal-length tables, builds FSE decode tables, and validates three repeat offsets. `ZSTD_decompress_insertDictionary()` then references the remaining dictionary content as history.

## Dependencies

This file depends on common Zstd allocation, error, memory, bit, FSE, HUF, and internal frame/block definitions. It uses `<linux/xxhash.h>` for optional content checksum validation. It includes `zstd_decompress_internal.h` for context internals, `zstd_ddict.h` for DDict access and parameter copying, and `zstd_decompress_block.h` for block-level decompression.

It calls into `huf_decompress.c` through `HUF_readDTableX1_wksp()` or `HUF_readDTableX2_wksp()` when parsing dictionary entropy tables, and into the block decompressor for compressed block payloads.

## Integration Points

`zstd_ddict.c` creates digested dictionaries whose parsed entropy state is consumed here by `ZSTD_decompressBegin_usingDDict()`. The public Linux Zstd API surfaces many functions defined in this file.

The block decompressor integrates at `ZSTD_decompressBlock_internal()`, while this file provides frame-level history, dictionary pointers, entropy pointers, checksum policy, block type dispatch, and stream buffering. Skippable-frame helpers are shared by size queries and decompression paths.

Multiple-DDict support integrates `ZSTD_DCtx_refDDict()`, `ZSTD_DDictHashSet_addDDict()`, and `ZSTD_DCtx_selectFrameDDict()` so frame dict IDs can select among previously referenced dictionaries.

## Risks

- Frame parsing must reject incomplete input distinctly from corrupt input; many APIs return positive "need more bytes" values as well as error codes.
- Dictionary ID mismatch is a hard error outside fuzzing builds, so dictionary state must be reset and copied consistently.
- In-place decompression is sensitive to input/output overlap; `ZSTD_decompressFrame()` narrows the output block end before compressed-block decode to avoid overwriting unread input.
- Streaming has two interacting state machines. Bugs in `expected`, `stage`, `streamStage`, `inPos`, or hostage-byte handling can cause stalls, no-forward-progress errors, or dropped bytes.
- Buffer sizing depends on window size, block size, frame content size, and the stable-output mode. Static contexts cannot grow beyond their provided workspace.
- The DDict hash set uses dict ID zero as an empty sentinel through `ZSTD_getDictID_fromDDict(NULL) == 0`, so zero-ID dictionaries are not useful for lookup by frame ID.
- Checksum verification is optional per frame and can be forced off; tests must account for both modes.

## Test and Build Signals

Build coverage should include heap and static contexts, magicless format, streaming and one-shot APIs, multiple-DDict mode, stable output buffers, disabled Huffman assembly, and constrained max block/window parameters.

Runtime signals should cover valid frames with known and unknown content size, multi-frame inputs, skippable frames, raw/RLE/compressed blocks, checksum success and failure, incomplete headers, incomplete blocks, invalid magic, wrong dictionary ID, content-only dictionaries, full Zstd dictionaries, DDict reuse, and streaming with small input/output buffers. Error paths should report `srcSize_wrong`, `prefix_unknown`, `dictionary_wrong`, `checksum_wrong`, `dstSize_tooSmall`, or no-forward-progress errors as appropriate.
