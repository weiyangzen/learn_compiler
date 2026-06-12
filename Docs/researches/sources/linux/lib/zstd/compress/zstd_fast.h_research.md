# Research: sources/linux/lib/zstd/compress/zstd_fast.h

## Purpose
`zstd_fast.h` declares the single-hash-table fast block compressor interface and hash-table prefill routine. This path targets Zstd's fastest compression strategies.

## Important APIs/data structures
The header declares `ZSTD_fillHashTable()`, `ZSTD_compressBlock_fast()`, `ZSTD_compressBlock_fast_dictMatchState()`, and `ZSTD_compressBlock_fast_extDict()`. All compression functions consume `ZSTD_MatchState_t`, `SeqStore_t`, an array of `ZSTD_REP_NUM` repeat offsets, a source pointer, and a source size. `ZSTD_fillHashTable()` also takes `ZSTD_dictTableLoadMethod_e` and `ZSTD_tableFillPurpose_e` to distinguish fast/full dictionary loading and CDict/CCtx table formats.

## Control flow
The header contains only declarations. Its API separates three dictionary modes: no dictionary, attached dictionary match state, and external dictionary. Runtime selection is handled elsewhere through the block compressor selector.

## Dependencies
It includes common memory typedefs and `zstd_compress_internal.h`, which supplies match-state, sequence-store, repeat-code, and dictionary-mode definitions.

## Integration points
The fast compressor functions are installed by the internal compressor selector for `ZSTD_fast`-style strategies. The prefill API is used when preparing dictionaries or preserving a context's prefix hash table before block compression. The output sequences are later consumed by sequence-code and entropy-compression stages.

## Risks
The declarations assume the match state contains a hash table sized for `cParams.hashLog` and that window fields are valid for the selected dictionary mode. Calling the wrong variant for the match state's dictionary configuration can cause invalid index interpretation.

## Test/build signals
Build coverage should verify prototypes match the implementations and selector declarations. Runtime tests should cover all three variants, multiple `minMatch` values, dictionary table loading modes, and repeat-offset preservation across blocks.
