# Research: sources/linux/lib/zstd/compress/zstd_opt.c

## Purpose

`zstd_opt.c` implements zstd's binary-tree optimal parsing strategies: btopt, btultra, and btultra2. It prices literals, literal lengths, offsets, and match lengths; gathers all relevant match candidates; then uses dynamic programming to choose a low-cost sequence path through a block.

## Important APIs/Data Structures

- Public entry points include `ZSTD_compressBlock_btopt*()`, `ZSTD_compressBlock_btultra*()`, and `ZSTD_compressBlock_btultra2()`.
- `ZSTD_updateTree()` is exposed for dictionary loading and fills the binary tree match structure up to a target input pointer.
- `optState_t` in `ms->opt` holds frequency tables, sums, literal compression mode, symbol costs, `priceTable`, and `matchTable`.
- `ZSTD_optimal_t` entries store parser state for a position: price, match length, literal length, offBase, and repcode history.
- `ZSTD_match_t` entries hold candidate offBase and length.
- `ZSTD_getAllMatchesFn` is a function pointer type selected by dictionary mode and minimum match length.
- `ZSTD_optLdm_t` is a local helper struct that adapts raw LDM sequences into optional match candidates.

## Control Flow

Statistics and prices are prepared by `ZSTD_rescaleFreqs()`. On a first block, it either uses predefined costs, dictionary-derived Huffman/FSE costs, or source literal histograms plus baseline sequence distributions. On later blocks, it downscales accumulated frequencies. `ZSTD_setBasePrices()` refreshes base symbol prices.

Binary-tree maintenance starts with `ZSTD_insertBt1()` and `ZSTD_updateTree_internal()`. `ZSTD_insertBtAndGetAllMatches()` checks repcodes, optional 3-byte hash matches, normal binary-tree matches, extDict matches, and dictionary match-state matches, appending increasingly longer candidates to `matches`.

`ZSTD_selectBtGetAllMatches()` chooses a generated `ZSTD_btGetAllMatches_*` wrapper by dictionary mode and match length.

`ZSTD_compressBlock_opt_generic()` is the main parser. It initializes LDM candidate state, rescales frequencies, then scans the block. At a match position it initializes `opt[0]`, prices initial matches, walks forward through the price table, updates literal-only transitions, updates repcode history at confirmed match endpoints, evaluates new matches at future positions, and stops early for sufficiently long or table-ending matches. It then backtracks the shortest path, emits sequences with `ZSTD_storeSeq()`, updates adaptive stats with `ZSTD_updateStats()`, and refreshes base prices.

`ZSTD_compressBlock_btultra2()` can run a first pass through `ZSTD_initStats_ultra()` on eligible first blocks to seed more accurate statistics, then resets sequence/history state and compresses for real.

## Dependencies

- Includes `zstd_compress_internal.h`, `hist.h`, and `zstd_opt.h`.
- Uses Huffman and FSE cost helpers through `optPtr->symbolCosts`, `HUF_getNbBitsFromCTable()`, `FSE_initCState()`, and `FSE_getMaxNbBits()`.
- Uses zstd internals such as `ZSTD_hashPtr()`, `ZSTD_hash3Ptr()`, `ZSTD_count()`, `ZSTD_count_2segments()`, `ZSTD_storeSeq()`, `ZSTD_newRep()`, `ZSTD_resetSeqStore()`, and window-bound helpers.
- LDM integration reads `ms->ldmSeqStore` as a `RawSeqStore_t` candidate source.
- Conditional compilation depends on `ZSTD_EXCLUDE_BTLAZY2_BLOCK_COMPRESSOR`, `ZSTD_EXCLUDE_BTOPT_BLOCK_COMPRESSOR`, and `ZSTD_EXCLUDE_BTULTRA_BLOCK_COMPRESSOR`.

## Integration Points

- Higher-level strategy selection reaches this file through `zstd_opt.h` macros.
- Dictionary loading can call `ZSTD_updateTree()` to prefill binary-tree search state.
- LDM preprocessing integrates through `ms->ldmSeqStore`; this file treats long-distance matches as candidates rather than mandatory sequences.
- Sequence output and adaptive entropy stats feed the downstream zstd sequence encoder.

## Risks

- Optimal parsing depends on bounded arrays (`ZSTD_OPT_NUM`, `ZSTD_OPT_SIZE`); off-by-one mistakes can corrupt the price table.
- Price heuristics intentionally balance ratio and decompression speed, so small changes can cause broad compression-output changes.
- Repcode history is updated at selected parse states, not during every comparison; incorrect timing can emit invalid or suboptimal repcodes.
- `btultra2` mutates history after its statistics pass; its narrow first-block/no-dictionary/no-LDM contract must hold.
- ExtDict and dictMatchState matching require correct index-delta handling across base pointers.

## Test/Build Signals

- Tests should cover btopt, btultra, btultra2, extDict, dictMatchState, first-block dictionary/no-dictionary cases, and LDM candidate interaction.
- Round-trip validation should be paired with compressed-size regression tracking because expected outputs can change while still decompressing correctly.
- Debug builds exercise parser invariants, price overflow checks, tree consistency, and table bounds.
- Build coverage should include feature-exclusion combinations to ensure gated wrappers and `ZSTD_updateTree()` availability match the header.
