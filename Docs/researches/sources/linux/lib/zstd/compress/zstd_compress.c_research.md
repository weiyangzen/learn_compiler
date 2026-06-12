# Research: sources/linux/lib/zstd/compress/zstd_compress.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_7a378323ea4a_0001: lines 1-5966
- chunk_1b5d2bace095_0002: lines 5967-7634

## Synthesized Findings

### chunk_7a378323ea4a_0001 lines 1-5966

# Chunk Research: chunk_7a378323ea4a_0001

Source: `sources/linux/lib/zstd/compress/zstd_compress.c`  
Line range: 1-5966

## Scope

This chunk covers the beginning through the legacy/initial streaming initialization boundary of the Linux kernel copy of Zstandard compression. It includes context and CDict memory management, compression parameter APIs, parameter adjustment and memory estimation, match-state reset/reuse, dictionary loading and attachment/copy decisions, sequence generation, entropy-table construction, block/frame compression paths, one-shot compression APIs, dictionary creation APIs, and CStream initialization up to `ZSTD_initCStream()` plus the start of `ZSTD_nextInputSizeHint()`.

## APIs and Entry Points

Public or exported-style APIs visible in this chunk include:

- Bounds and sizing: `ZSTD_compressBound()`, `ZSTD_sizeof_CCtx()`, `ZSTD_sizeof_CStream()`, `ZSTD_estimateCCtxSize*()`, `ZSTD_estimateCStreamSize*()`, `ZSTD_estimateCDictSize*()`, `ZSTD_sizeof_CDict()`, `ZSTD_CStreamInSize()`, `ZSTD_CStreamOutSize()`, `ZSTD_sequenceBound()`.
- CCtx lifecycle: `ZSTD_createCCtx()`, `ZSTD_createCCtx_advanced()`, `ZSTD_initStaticCCtx()`, `ZSTD_freeCCtx()`, `ZSTD_CCtx_reset()`.
- Parameter API: `ZSTD_createCCtxParams()`, `ZSTD_freeCCtxParams()`, `ZSTD_CCtxParams_reset()`, `ZSTD_CCtxParams_init()`, `ZSTD_CCtxParams_init_advanced()`, `ZSTD_cParam_getBounds()`, `ZSTD_CCtx_setParameter()`, `ZSTD_CCtxParams_setParameter()`, `ZSTD_CCtx_getParameter()`, `ZSTD_CCtxParams_getParameter()`, `ZSTD_CCtx_setParametersUsingCCtxParams()`, `ZSTD_CCtx_setCParams()`, `ZSTD_CCtx_setFParams()`, `ZSTD_CCtx_setParams()`, `ZSTD_CCtx_setPledgedSrcSize()`.
- Dictionary and prefix APIs: `ZSTD_CCtx_loadDictionary_advanced()`, `ZSTD_CCtx_loadDictionary_byReference()`, `ZSTD_CCtx_loadDictionary()`, `ZSTD_CCtx_refCDict()`, `ZSTD_CCtx_refPrefix()`, `ZSTD_CCtx_refPrefix_advanced()`, `ZSTD_createCDict*()`, `ZSTD_initStaticCDict()`, `ZSTD_freeCDict()`, `ZSTD_getCParamsFromCDict()`, `ZSTD_getDictID_fromCDict()`.
- Compression APIs: `ZSTD_compressBegin*()`, `ZSTD_compressContinue*()`, `ZSTD_compressBlock*()`, `ZSTD_compressEnd*()`, `ZSTD_compress_advanced()`, `ZSTD_compress_advanced_internal()`, `ZSTD_compress_usingDict()`, `ZSTD_compressCCtx()`, `ZSTD_compress()`, `ZSTD_compress_usingCDict*()`.
- Sequence APIs: `ZSTD_getSeqStore()`, `ZSTD_seqToCodes()`, `ZSTD_generateSequences()`, `ZSTD_mergeBlockDelimiters()`, `ZSTD_referenceExternalSequences()`.
- Streaming initialization: `ZSTD_createCStream()`, `ZSTD_initStaticCStream()`, `ZSTD_createCStream_advanced()`, `ZSTD_freeCStream()`, `ZSTD_resetCStream()`, `ZSTD_initCStream_internal()`, `ZSTD_initCStream_usingCDict*()`, `ZSTD_initCStream_advanced()`, `ZSTD_initCStream_usingDict()`, `ZSTD_initCStream_srcSize()`, `ZSTD_initCStream()`.

Important internal pivots include `ZSTD_resetCCtx_internal()`, `ZSTD_reset_matchState()`, `ZSTD_compressBegin_internal()`, `ZSTD_compressContinue_internal()`, `ZSTD_compress_frameChunk()`, `ZSTD_buildSeqStore()`, `ZSTD_entropyCompressSeqStore_internal()`, `ZSTD_compressBlock_internal()`, `ZSTD_compressBlock_splitBlock()`, and `ZSTD_compressBlock_targetCBlockSize()`.

## Control Flow

The normal one-shot path is `ZSTD_compress()` -> create CCtx -> `ZSTD_compressCCtx()` -> `ZSTD_compress_usingDict()` -> derive `ZSTD_CCtx_params` from compression level/source size/dict size -> `ZSTD_compress_advanced_internal()` -> `ZSTD_compressBegin_internal()` -> `ZSTD_compressEnd_public()`. Begin/reset resolves parameters, allocates or reuses workspace, optionally inserts or attaches a dictionary, initializes block/match/entropy state, then end performs frame header emission, block compression, epilogue/checksum, and pledged-size validation.

Context reset is centralized by `ZSTD_resetCCtx_internal()`. It copies requested params into `appliedParams`, resolves LDM settings, computes window/block sizes and all workspace needs, resizes dynamic workspaces when needed, resets or reuses indices depending on overflow/dictionary size/initialization, reserves tables/buffers/seq stores, initializes compressed block state and match state, and records buffer mode and stage. Static contexts cannot resize and reject incompatible allocation paths.

Dictionary use has three main flows. Local dictionaries loaded on a CCtx are deferred as `localDict` and digested into a `CDict` by `ZSTD_initLocalDict()`. Explicit CDicts can be attached by reference through `dictMatchState` for small/unknown inputs or copied into CCtx tables for larger inputs. Raw/full dictionaries loaded directly are parsed by `ZSTD_compress_insertDictionary()`, which dispatches to raw content loading or full zstd dictionary entropy/table loading.

Block compression first updates windows and max-distance constraints, optionally pre-splits full blocks using `zstd_preSplit.h`, then chooses among target compressed block size, post-sequence block splitting, or ordinary block compression. Ordinary compression builds a `SeqStore_t`, selects an internal matchfinder or external sequence producer path, encodes literals and sequences with HUF/FSE, and falls back to raw/RLE blocks when compression is not profitable or hits compatibility corner cases.

## State and Data Structures

`ZSTD_CCtx` is the central mutable state holder: requested/applied/simple params, workspace, block states, match state, sequence store, buffers, streaming stages, dictionary references, checksum state, progress counters, LDM state, external sequence state, and optional sequence collector. `ZSTD_CDict_s` owns or references dictionary content, its own workspace, match state, compressed block state, entropy workspace, custom allocator, dictID, compression level marker, and resolved row matchfinder mode.

`ZSTD_compressedBlockState_t` carries repcodes and entropy tables. Two instances (`prevCBlock` and `nextCBlock`) are swapped by `ZSTD_blockState_confirmRepcodesAndEntropyTables()` when a compressed block is accepted. Raw/RLE fallback paths deliberately avoid accepting new entropy/repcodes and may restore simulated decompression repcodes during split-block compression.

`ZSTD_MatchState_t` owns hash/chain/hash3/tag tables, current window, next update index, loaded dictionary boundary, optional attached dictionary match state, strategy params, LDM sequence pointer, row matchfinder salt/row hash log, and optimal parser scratch. `ZSTD_reset_matchState()` allocates table shapes from resolved params and reset policy.

`SeqStore_t` holds literals, sequences, generated LL/ML/OF code buffers, maximum capacities, and long-length metadata. The block splitter derives sub-views over this structure without copying sequence content, which makes pointer/long-length adjustments central to correctness.

## Dependencies

This file depends on common zstd infrastructure for allocation/workspace (`allocations.h`, `zstd_deps.h`, `zstd_compress_internal.h`), memory and bit helpers (`mem.h`, `bits.h`), error macros, HUF/FSE entropy (`huf.h`, `fse.h`, `hist.h`), sequence/literal compression helpers, all strategy-specific matchfinders (`zstd_fast.h`, `zstd_double_fast.h`, `zstd_lazy.h`, `zstd_opt.h`), LDM (`zstd_ldm.h`), superblocks (`zstd_compress_superblock.h`), and pre-splitting (`zstd_preSplit.h`).

Key external functions/macros used but not defined in this chunk include workspace primitives `ZSTD_cwksp_*`, window helpers `ZSTD_window_*`, entropy builders/selectors `ZSTD_selectEncodingType()`, `ZSTD_buildCTable()`, `ZSTD_encodeSequences()`, literal/block emitters `ZSTD_compressLiterals()`, `ZSTD_noCompressBlock()`, `ZSTD_rleCompressBlock()`, matchfinder table fillers and block compressors, LDM generators/compressors, and parameter tables implemented later in this same source beyond the requested range.

## Risks and Edge Cases

- Stage discipline is strict. Many setters and dictionary APIs require `zcss_init`; begin/continue/end use a separate `ZSTDcs_*` stage. Misordered calls intentionally return `stage_wrong`.
- Workspace sizing and reuse are delicate. Dynamic contexts can resize and reset indices; static contexts cannot. Dirty table policies (`makeClean` vs `leaveDirty`) must match subsequent copying/initialization.
- Dictionary handling has several correctness-sensitive modes: by-reference lifetime, by-copy allocation, attached CDict match state adjacency, copied tables with tagged index stripping, full dictionary entropy validity, repcode validation, and large dictionary truncation to avoid U32 index/tag overflow.
- Row matchfinder mode is auto-resolved differently for kernel constraints, and table allocation changes when row hashing is active. CDicts store resolved row mode so CCtx use remains consistent with CDict construction.
- Pledged source size uses `pledgedSrcSizePlusOne` to represent known sizes including zero. Compatibility code still treats some public streaming `0` sizes as unknown.
- Block splitting can perturb repcode history when sub-blocks are emitted raw/RLE. The chunk contains explicit compression-side/decompression-side repcode simulation to repair offsets.
- Entropy table repeat modes are intentionally downgraded from valid to check in multiple places to avoid invalid reuse across blocks/dictionaries.
- External sequence producers cannot currently combine with LDM; error fallback depends on `enableMatchFinderFallback`.
- There are compatibility fallbacks for old decoders: avoiding first-block RLE in some cases and avoiding tiny final compressed sequence metadata that older zstd decoders mishandled.
- Several branches are compile-time conditional on excluded compressors. Parameter adjustment cascades unsupported strategies downward.

## Unresolved Cross-Chunk References

- Functions after line 5966 complete streaming compression (`ZSTD_compressStream*`, stable buffer checks, `ZSTD_compress2()`, external sequence transfer/conversion APIs, `ZSTD_flushStream()`, `ZSTD_endStream()`, and compression level tables). This chunk ends immediately before those streaming bodies.
- Forward-declared `ZSTD_getCParams_internal()`, `ZSTD_getParams_internal()`, and dedicated dictionary search helpers are implemented after this chunk and are required to understand exact level-to-parameter selection.
- `ZSTD_transferSequences_wBlockDelim()` is forward declared in this chunk and implemented later; it is central to external sequence producer behavior.
- Many strategy compressor symbols are selected here but implemented in other files included by headers (`zstd_fast`, `zstd_double_fast`, `zstd_lazy`, `zstd_opt`).
- Workspace layout, CCtx struct fields, constants, and error macros are defined in headers, especially `zstd_compress_internal.h` and common zstd headers.


### chunk_1b5d2bace095_0002 lines 5967-7634

# Chunk Research: chunk_1b5d2bace095_0002

Source path: `sources/linux/lib/zstd/compress/zstd_compress.c`
Line range: 5967-7634

## Scope

This chunk is the final section of `zstd_compress.c`. It starts at the tail of the legacy stream initialization wrapper, then covers single-thread streaming compression, stable input/output buffer checks, one-shot `ZSTD_compress2()`, external sequence compression APIs, sequence-to-internal-store conversion helpers, sequence-and-literals compression, stream flush/end wrappers, compression-level parameter lookup, and registration of an external sequence producer callback.

The chunk is split across several logical surfaces:

- Streaming API implementation: `ZSTD_compressStream()`, `ZSTD_compressStream2()`, `ZSTD_flushStream()`, and `ZSTD_endStream()`.
- Simple-buffer adapter and one-shot stable-buffer compression: `ZSTD_compressStream2_simpleArgs()` and `ZSTD_compress2()`.
- Experimental/static sequence APIs: `ZSTD_compressSequences()`, `ZSTD_convertBlockSequences()`, `ZSTD_get1BlockSummary()`, and `ZSTD_compressSequencesAndLiterals()`.
- Compression parameter public helpers: `ZSTD_maxCLevel()`, `ZSTD_minCLevel()`, `ZSTD_defaultCLevel()`, `ZSTD_getCParams()`, and `ZSTD_getParams()`.
- External sequence producer registration: `ZSTD_registerSequenceProducer()` and `ZSTD_CCtxParams_registerSequenceProducer()`.

The chunk ends at the end of the source file.

## APIs And Helpers Defined

Streaming helpers and APIs:

- `ZSTD_nextInputSizeHint(const ZSTD_CCtx* cctx)` returns the next recommended input size. In stable-input mode it reports `blockSizeMax - stableIn_notConsumed`; in buffered mode it reports remaining space to `inBuffTarget`, falling back to `blockSizeMax` when the current target is reached.
- `ZSTD_compressStream_generic(ZSTD_CStream* zcs, ZSTD_outBuffer* output, ZSTD_inBuffer* input, ZSTD_EndDirective flushMode)` is the core single-thread streaming state machine for `ZSTD_e_continue`, `ZSTD_e_flush`, and `ZSTD_e_end`.
- `ZSTD_compressStream(ZSTD_CStream* zcs, ZSTD_outBuffer* output, ZSTD_inBuffer* input)` is the legacy continue-only wrapper over `ZSTD_compressStream2()`.
- `ZSTD_setBufferExpectations()` and `ZSTD_checkBufferStability()` implement stable input/output buffer contracts across streaming calls.
- `ZSTD_CCtx_init_compressStream2()` performs the transparent initialization stage for `ZSTD_compressStream2()` and sequence APIs, resolving requested params, dictionaries, LDM, row match finder, sequence validation, max block size, and external repcode search.
- `ZSTD_compressStream2()` validates buffers/end directive, lazily initializes the context, enforces stable-buffer expectations, invokes the generic streaming compressor, and returns the remaining amount buffered in `outBuff`.
- `ZSTD_compressStream2_simpleArgs()` adapts pointer/position arguments to `ZSTD_inBuffer` and `ZSTD_outBuffer`.
- `ZSTD_compress2()` resets the session, temporarily forces stable in/out buffer modes, runs `ZSTD_compressStream2_simpleArgs(..., ZSTD_e_end)`, restores the requested buffer modes, and returns the produced output size.

External sequence conversion and compression:

- `ZSTD_validateSequence()` checks external sequence offset and match length against the current window, dictionary size, minMatch, and whether an external sequence producer is in use.
- `ZSTD_finalizeOffBase()` maps a raw match offset to an internal `offBase`, selecting repeat-code encodings when the raw offset matches current repcodes and the literal-length-zero rule applies.
- `ZSTD_transferSequences_wBlockDelim()` copies explicit-block-delimited `ZSTD_Sequence` entries into `cctx->seqStore`, validates them if requested, updates repcodes, stores delimiter literals, and advances `ZSTD_SequencePosition`.
- `ZSTD_transferSequences_noDelim()` copies sequences without explicit block delimiters into a target block size, possibly splitting or backing off a final match to avoid invalid small matches across block boundaries.
- `ZSTD_selectSequenceCopier()` chooses one of the two transfer functions from `appliedParams.blockDelimiters`.
- `blockSize_explicitDelimiter()` scans for the next delimiter sequence and sums its represented block size.
- `determine_blockSize()` chooses a block size based on delimiter mode, `blockSizeMax`, remaining source size, and sequence position.
- `ZSTD_compressSequences_internal()` emits all compressed blocks for `ZSTD_compressSequences()`, including no-compress and RLE fallbacks.
- `ZSTD_compressSequences()` initializes a frame from a full source buffer plus externally provided sequences, writes the frame header, optionally updates checksum state, compresses blocks, and appends a checksum when requested.
- `convertSequences_noRepcodes()` has an AVX2 implementation under `__AVX2__` and a scalar fallback. It converts public `ZSTD_Sequence` entries to internal `SeqDef` entries when repcode resolution is disabled and detects one long literal or match length.
- `ZSTD_convertBlockSequences()` converts one explicit-delimited block of sequences into `seqStore`, with or without repcode resolution, and updates `nextCBlock->rep`.
- `ZSTD_get1BlockSummary()` has an AVX2 implementation under `ZSTD_ARCH_X86_AVX2` and a scalar fallback. It scans to the next end-of-block sequence and returns number of sequences, block size, and literal size.
- `ZSTD_compressSequencesAndLiterals_internal()` compresses explicit-delimited sequences when the caller provides only the literals buffer rather than the full source buffer.
- `ZSTD_compressSequencesAndLiterals()` initializes a frame for the sequences-and-literals API, rejects incompatible modes, writes the frame header, and delegates block emission to the internal helper.

Finalize, parameter, and registration APIs:

- `inBuffer_forEndFlush()` supplies an empty input buffer for flush/end, or the previously expected input buffer in stable-input mode.
- `ZSTD_flushStream()` calls `ZSTD_compressStream2(..., ZSTD_e_flush)` without ingesting more input.
- `ZSTD_endStream()` calls `ZSTD_compressStream2(..., ZSTD_e_end)` and, in single-thread mode, adjusts the remaining-to-flush estimate for a possible final block header and checksum.
- `ZSTD_maxCLevel()`, `ZSTD_minCLevel()`, and `ZSTD_defaultCLevel()` expose compile-time compression-level limits/defaults.
- Dedicated-dictionary-search helpers adjust or revert `hashLog` for greedy/lazy strategies and check support constraints.
- `ZSTD_getCParamRowSize()`, `ZSTD_getCParams_internal()`, `ZSTD_getCParams()`, `ZSTD_getParams_internal()`, and `ZSTD_getParams()` choose default compression-parameter rows from `clevels.h`, handle unknown sizes and negative levels, then refine with `ZSTD_adjustCParams_internal()`.
- `ZSTD_registerSequenceProducer()` and `ZSTD_CCtxParams_registerSequenceProducer()` install or clear an external sequence producer callback and opaque state in requested CCtx params.

## Control Flow

Streaming compression flow:

1. `ZSTD_compressStream2()` checks `input->pos <= input->size`, `output->pos <= output->size`, and valid `endOp`.
2. If `streamStage == zcss_init`, it may defer initialization in stable-input mode when `endOp == ZSTD_e_continue` and less than one block is available. In that deferred path it pretends the input is consumed, records `expectedInBuffer`, accumulates `stableIn_notConsumed`, and returns a minimum header-size hint.
3. Otherwise `ZSTD_CCtx_init_compressStream2()` resolves parameters and dictionaries, calls `ZSTD_compressBegin_internal(..., ZSTDb_buffered)`, initializes buffer positions/targets, and sets `streamStage = zcss_load`.
4. `ZSTD_checkBufferStability()` verifies stable input has the same `src` and `pos` as expected, and stable output has the same remaining capacity as expected.
5. `ZSTD_compressStream_generic()` runs a loop over `zcs->streamStage`.
6. In `zcss_load`, an `end` call with enough destination space and no buffered input short-circuits directly to `ZSTD_compressEnd_public()`.
7. Otherwise buffered-input mode loads into `inBuff` up to `inBuffTarget`; stable-input mode either delays until it has a full block on continue, or compresses directly from caller memory.
8. The current block is compressed via `ZSTD_compressContinue_public()` or `ZSTD_compressEnd_public()`. If output space is large enough, compression writes directly to the caller output; otherwise it writes into `outBuff`.
9. If internal `outBuff` was used, state falls through to `zcss_flush`, where data is copied to caller output until either output fills or the internal buffer is empty.
10. On frame completion, the context is reset with `ZSTD_CCtx_reset(..., ZSTD_reset_session_only)` and later calls can start a new frame.

`ZSTD_compress2()` flow:

1. Save requested input/output buffer modes.
2. Reset the session and force requested modes to `ZSTD_bm_stable`.
3. Invoke the stream2 simple-args wrapper with `ZSTD_e_end`.
4. Restore requested buffer modes even before checking the compression result.
5. Convert an incomplete nonzero result into `dstSize_tooSmall`; otherwise return produced byte count.

`ZSTD_compressSequences()` flow:

1. Initializes the compression context with `ZSTD_e_end` and `srcSize`.
2. Writes a frame header with `ZSTD_writeFrameHeader()`.
3. If checksumming is enabled and source is nonempty, updates `xxhState` from the full source buffer.
4. `ZSTD_compressSequences_internal()` selects a sequence copier based on delimiter mode.
5. For each block, it determines the block size, resets `seqStore`, copies/validates external sequences into `seqStore`, and emits a block.
6. Very small blocks are emitted uncompressed. Other blocks are entropy-compressed, downgraded to RLE when possible, or downgraded to no-compress if entropy compression returns zero.
7. Compressed blocks confirm repcodes/entropy tables and write a 3-byte zstd block header.
8. The wrapper appends a frame checksum when enabled.

`ZSTD_compressSequencesAndLiterals()` flow:

1. Rejects `litCapacity < litSize`, then initializes with `ZSTD_e_end`.
2. Rejects no-delimiter mode, sequence validation mode, and frame checksum mode because this API only has literals, not the full source.
3. Writes a frame header.
4. `ZSTD_compressSequencesAndLiterals_internal()` requires at least one end-of-block sequence, handles an empty-frame special case, repeatedly summarizes the next explicit block, converts its sequences, and entropy-compresses sequences using the provided literals slice.
5. Unlike `ZSTD_compressSequences()`, this path cannot emit no-compress blocks when entropy compression is ineffective because it lacks the full source needed to reconstruct the raw block. It returns `cannotProduce_uncompressedBlock` instead.
6. It verifies that all literals and exactly `srcSize` bytes represented by sequences were consumed.

Parameter lookup flow:

1. `ZSTD_getCParams()` and `ZSTD_getParams()` translate `srcSizeHint == 0` to `ZSTD_CONTENTSIZE_UNKNOWN`.
2. `ZSTD_getCParamRowSize()` folds dictionary size into row selection except in attach-dictionary mode, and adds a small unknown-size adjustment when a dictionary is present.
3. `ZSTD_getCParams_internal()` chooses one of four default tables by row size and one compression-level row, clamps positive levels to `ZSTD_MAX_CLEVEL`, maps level 0 to default, maps negative levels to fast row 0, and stores negative-level acceleration in `targetLength`.
4. Returned parameters are refined by `ZSTD_adjustCParams_internal()`.

## State And Data Effects

This chunk mutates the compression context heavily:

- Streaming fields: `inBuffPos`, `inBuffTarget`, `inToCompress`, `outBuffContentSize`, `outBuffFlushedSize`, `streamStage`, `frameEnded`, `stableIn_notConsumed`, `expectedInBuffer`, and `expectedOutBufferSize`.
- Session setup fields: `pledgedSrcSizePlusOne`, `appliedParams`, `blockSizeMax`, frame/header state initialized by `ZSTD_compressBegin_internal()`, and dictionary-related state through `ZSTD_initLocalDict()` and single-use `prefixDict` clearing.
- Sequence compression fields: `seqStore`, `blockState.nextCBlock->rep`, `blockState.prevCBlock->entropy` repeat modes, `isFirstBlock`, `xxhState`, and output counters.
- Parameter registration fields: `requestedParams.extSeqProdFunc` and `requestedParams.extSeqProdState`.

Input/output mutation:

- Streaming APIs update `input->pos` and `output->pos`.
- Stable-input deferral can set `input->pos = input->size` even though the bytes remain logically uncompressed until a later full block, flush, or end call.
- `ZSTD_compressStream2_simpleArgs()` writes back `*dstPos` and `*srcPos` after the wrapped call.
- Sequence compression writes frame headers, block headers, block payloads, and optional checksums into caller `dst`.

Static data introduced:

- `#include "clevels.h"` supplies `ZSTD_defaultCParameters`.
- Compression level helpers read `ZSTD_MAX_CLEVEL`, `ZSTD_TARGETLENGTH_MAX`, and `ZSTD_CLEVEL_DEFAULT`.

## Dependencies

Local dependencies from earlier parts of `zstd_compress.c`:

- Context creation/reset and init helpers: `ZSTD_CCtx_reset()`, `ZSTD_initLocalDict()`, `ZSTD_getCParamMode()`, `ZSTD_getCParamsFromCCtxParams()`, `ZSTD_compressBegin_internal()`.
- Frame/block output helpers: `ZSTD_writeFrameHeader()`, `ZSTD_writeLastEmptyBlock()` indirectly through `ZSTD_compressEnd_public()`, `ZSTD_noCompressBlock()`, `ZSTD_rleCompressBlock()`, and `MEM_writeLE24/LE32`.
- Core compression and entropy helpers: `ZSTD_compressContinue_public()`, `ZSTD_compressEnd_public()`, `ZSTD_entropyCompressSeqStore()`, `ZSTD_entropyCompressSeqStore_internal()`, `ZSTD_blockState_confirmRepcodesAndEntropyTables()`.
- Sequence-store helpers: `ZSTD_resetSeqStore()`, `ZSTD_storeSeq()`, `ZSTD_storeSeqOnly()`, `ZSTD_storeLastLiterals()`, `ZSTD_maybeRLE()`, and `ZSTD_isRLE()`.
- Parameter resolvers: `ZSTD_resolveBlockSplitterMode()`, `ZSTD_resolveEnableLdm()`, `ZSTD_resolveRowMatchFinderMode()`, `ZSTD_resolveExternalSequenceValidation()`, `ZSTD_resolveMaxBlockSize()`, `ZSTD_resolveExternalRepcodeSearch()`, and `ZSTD_adjustCParams_internal()`.

Header/type dependencies:

- `ZSTD_CCtx`, `ZSTD_CStream`, streaming buffers, `ZSTD_EndDirective`, `ZSTD_Sequence`, `ZSTD_SequenceFormat_e`, and callback types come from public zstd headers under `sources/linux/include/linux/zstd_lib.h`.
- Internal context fields, `SeqStore_t`, `SeqDef`, `ZSTD_SequencePosition`, `BlockSummary`, repcodes, and CCtx params fields come from `zstd_compress_internal.h`.
- Error/flow macros such as `RETURN_ERROR`, `RETURN_ERROR_IF`, `FORWARD_IF_ERROR`, `ERROR`, `ZSTD_isError`, and `DEBUGLOG` come from common zstd internals.
- `xxh64_update()` and `xxh64_digest()` provide checksum support.
- AVX2 paths depend on `<immintrin.h>` and structure layout static asserts. The file uses both `__AVX2__` and `ZSTD_ARCH_X86_AVX2` conditionals in this chunk.

External kernel wrapper dependencies:

- `sources/linux/lib/zstd/zstd_compress_module.c` uses `ZSTD_CCtxParams_registerSequenceProducer()`, `ZSTD_registerSequenceProducer()`, and `ZSTD_compressSequencesAndLiterals()` to expose kernel-facing compression-with-sequences helpers.

## Risks And Invariants

- The requested range starts mid-function at the final lines of `ZSTD_initCStream()`. The setup logic immediately before line 5967 is outside this chunk.
- `ZSTD_compressStream_generic()` assumes `ZSTD_CCtx_init_compressStream2()` has allocated `inBuff` and/or `outBuff` when buffered modes are active. The checks are asserts, not runtime errors.
- In stable-input mode, `stableIn_notConsumed` deliberately rewinds `input->pos` and `ip` at the start of later compression. Any caller violating the stable-buffer contract can cause stale data references; this chunk detects only pointer/position changes, not content mutation.
- Stable-output validation compares remaining output capacity, not the destination pointer in this chunk. The public contract and earlier parameter handling must ensure this is sufficient for the intended stable-output mode.
- The streaming shortcut for `ZSTD_e_end` writes directly to output when `ZSTD_compressBound()` fits or stable output allows returning `dstSize_tooSmall`. This path bypasses the internal flush stage and immediately resets the session after success.
- `ZSTD_compress2()` restores requested buffer modes after the call, but an error may still leave other context state undefined per the public streaming contract.
- `ZSTD_validateSequence()` checks offset and match-length lower bounds only when `validateSequences` is enabled. With validation disabled, invalid external sequences can drive undefined behavior downstream, matching the public experimental API warning.
- `ZSTD_transferSequences_noDelim()` logs `inSeqs[idx]` after its loop and asserts bounds, but the debug expression itself relies on `idx < inSeqsSize` in practical use. Correct callers must provide sequences that cover the requested source.
- No-delimiter mode ignores `externalRepSearch` and always computes repcodes during transfer; the TODO notes fast parsing support is absent for that mode.
- Explicit-delimiter mode requires a delimiter where `offset == 0` and `matchLength == 0`; missing or malformed delimiters return `externalSequences_invalid`.
- Repcodes are updated differently depending on whether expensive repcode resolution is enabled. When disabled, this chunk approximates history from the last one to three raw offsets after conversion; cross-chunk entropy/repcodes consumers rely on that state.
- `convertSequences_noRepcodes()` stores match length as `matchLength - MINMATCH`. It assumes sequence match lengths are valid; underflow would be possible for invalid inputs when validation is not protecting the path.
- Long length detection supports a single long literal or match length in `SeqStore_t`. Multiple long lengths would violate the `assert(longLen == 0)` assumptions.
- AVX2 conversion and block-summary paths depend on exact `ZSTD_Sequence` and `SeqDef` layout via static asserts. Any ABI/layout change must update both vector shuffles and scalar fallback expectations.
- `ZSTD_get1BlockSummary()` detects end-of-block using `matchLength == 0`; scalar additionally asserts `offset == 0`, while the AVX2 path breaks on zero match-length lanes and does not itself check offset before returning.
- `ZSTD_compressSequencesAndLiterals_internal()` has an empty-frame special case but then still enters `while (nbSequences)`. For the one empty delimiter case, downstream behavior depends on `ZSTD_get1BlockSummary()` and conversion handling; this is a subtle path to keep aligned with tests.
- `ZSTD_compressSequencesAndLiterals()` rejects checksum mode because it lacks the full source, while `ZSTD_compressSequences()` supports checksum by hashing `src`.
- The sequences-and-literals API cannot fall back to uncompressed blocks. Compression can fail with `cannotProduce_uncompressedBlock` for data that `ZSTD_compressSequences()` could still encode using the original source.
- `ZSTD_getCParamRowSize()` performs `srcSizeHint + dictSize + addedSize`; this relies on zstd's size conventions and callers avoiding meaningful overflow-sensitive interpretation of an oversized hint.
- Dedicated dict search mutates `hashLog` for selected strategies and then has a separate revert helper. Any cross-chunk caller enabling it must pair allocation/search-table sizing with the reverted working-context params correctly.

## Unresolved Cross-Chunk References

- Lines before 5967 contain the beginning of `ZSTD_initCStream()` and preceding CStream initialization helpers.
- Definitions of `ZSTD_CCtx_s`, `SeqStore_t`, `SeqDef`, `BlockSummary`, `ZSTD_SequencePosition`, repcode structures, and most parameter fields are in `zstd_compress_internal.h`, not this chunk.
- `ZSTD_compressBegin_internal()`, `ZSTD_compressContinue_public()`, and `ZSTD_compressEnd_public()` are earlier in this file and own frame header/epilogue details, match-state reset, dictionary loading, and checksum setup.
- Entropy encoding and block fallback helpers used by sequence APIs are earlier in this file or included compression modules.
- `ZSTD_defaultCParameters` comes from `clevels.h`, which is included inside this chunk but generated/maintained separately.
- Public API comments for stable input/output buffers, sequence formats, and experimental sequence APIs are in `sources/linux/include/linux/zstd_lib.h`.
- Kernel-facing callers in `zstd_compress_module.c` provide concrete external sequence producers and wrappers, but their state lifetimes and input contracts are outside this chunk.

