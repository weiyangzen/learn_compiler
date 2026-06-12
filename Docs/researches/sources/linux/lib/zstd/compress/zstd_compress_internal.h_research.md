# Research: sources/linux/lib/zstd/compress/zstd_compress_internal.h

## Purpose
`zstd_compress_internal.h` is the main private contract for Zstd compression modules. It defines compression context state, sequence storage, entropy state, match-state/window models, inline helpers for sequence storage and matching, and internal function declarations shared by compression implementation files.

## Important APIs/data structures
Core state types include `ZSTD_CCtx`, `ZSTD_CCtx_params`, `ZSTD_blockState_t`, `ZSTD_compressedBlockState_t`, `ZSTD_MatchState_t`, `ZSTD_window_t`, `SeqStore_t`, `SeqDef`, `rawSeq`, `RawSeqStore_t`, `optState_t`, `ldmState_t`, and `ZSTD_blockSplitCtx`. Entropy types include `ZSTD_hufCTables_t`, `ZSTD_fseCTables_t`, `ZSTD_entropyCTables_t`, and the matching metadata structs used by superblock compression.

Important inline APIs include `ZSTD_getSequenceLength()`, `ZSTD_LLcode()`, `ZSTD_MLcode()`, `ZSTD_noCompressBlock()`, `ZSTD_rleCompressBlock()`, `ZSTD_minGain()`, `ZSTD_literalsCompressionIsDisabled()`, `ZSTD_storeSeqOnly()`, `ZSTD_storeSeq()`, `ZSTD_updateRep()`, `ZSTD_newRep()`, `ZSTD_count()`, `ZSTD_count_2segments()`, `ZSTD_hashPtr()`, rolling-hash helpers, window-management helpers, and short-cache helpers `ZSTD_writeTaggedIndex()`/`ZSTD_comparePackedTags()`.

## Control flow
The header has many small inline flows that shape compressor behavior. Sequence storage copies literals into `SeqStore_t`, records the `offBase` sum type, stores match length as `matchLength - MINMATCH`, and tracks one possible long literal or match length through `longLengthType` and `longLengthPos`. Repcode updates rotate or reuse the three repeat offsets depending on whether `offBase` represents a full offset or repcode.

Match counting compares machine words first and finishes with 32-, 16-, and 8-bit checks. Two-segment counting bridges ext-dict matches by continuing from the current prefix when the match reaches the dictionary end. Hash selection dispatches by minimum match length from 4 through 8 bytes.

Window management tracks prefix and external dictionary index ranges. It can clear or initialize a window, detect ext-dict mode, choose dictionary mode, decide and apply overflow correction, enforce maximum distance, invalidate dictionaries, update the window for contiguous or non-contiguous input, and compute the lowest legal match index for prefix and ext-dict search.

## Dependencies
The header depends on common Zstd internals, bits helpers, workspace management via `zstd_cwksp.h`, and pre-split workspace sizing. It is included by most compression `.c` files in this set, so it intentionally exposes private definitions rather than public API.

## Integration points
Fast and double-fast match finders use the hash, count, window, repcode, and `ZSTD_storeSeq()` helpers to produce `SeqStore_t` entries. Literal and sequence compression use entropy-table structs, sequence definitions, and `ZSTD_minGain()`. Superblock compression uses sequence-length decoding, entropy metadata, no-compress block emission, and repcode regeneration. Workspace and block-state definitions connect this header to context initialization and memory allocation code elsewhere in lib/compress.

## Risks
This file is high blast radius: changing structure layout, sequence encoding, window index semantics, or repcode rules affects nearly every compression path. Many helpers rely on carefully bounded overreads, assertions, and intentional unsigned underflow. Long-length representation supports only one long literal or match length in a sequence store. Window overflow correction must preserve low cycle bits or chain/hash tables become invalid. External sequence APIs are documented as unsafe unless sequences are valid.

## Test/build signals
Build signals include compiling all compression strategies and dictionary modes. Runtime signals should cover sequence storage and long-length cases, repcode transitions, no-compress and RLE block headers, match counting across prefix and ext-dict segments, rolling hashes, window updates for contiguous and non-contiguous buffers, overflow correction, dictionary invalidation, and all block compressor selection modes.
