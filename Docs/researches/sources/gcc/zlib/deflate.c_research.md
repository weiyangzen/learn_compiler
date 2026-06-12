# Research: sources/gcc/zlib/deflate.c

## Purpose
`deflate.c` is zlib's core compressor implementation. It owns stream initialization, wrapper/header emission, window management, dictionary handling, flush semantics, and the actual block-generation strategies for stored, fast, slow, RLE, and Huffman-only compression.

## Important APIs/Data Structures
- Public entry points: `deflateInit_()`, `deflateInit2_()`, `deflateSetDictionary()`, `deflateGetDictionary()`, `deflateResetKeep()`, `deflateReset()`, `deflateSetHeader()`, `deflatePending()`, `deflatePrime()`, `deflateParams()`, `deflateTune()`, `deflateBound()`, `deflate()`, `deflateEnd()`, `deflateCopy()`.
- Internal enum `block_state`: `need_more`, `block_done`, `finish_started`, `finish_done` coordinates compressor progress with caller-visible return codes.
- `config configuration_table[]` maps compression levels to match-search heuristics and the block compressor to use.
- `deflate_state` from `deflate.h` is the central mutable state: sliding window, hash chains, pending output buffer, wrapper state, tree state, lookahead, match metadata, and tuning knobs.
- Macros such as `UPDATE_HASH`, `INSERT_STRING`, `CLEAR_HASH`, `FLUSH_BLOCK`, and `HCRC_UPDATE` encode key performance-sensitive operations.

## Control Flow
- `deflateInit2_()` validates version, wrapper mode, window/memory parameters, allocates `deflate_state` and its buffers, selects defaults, then delegates to `deflateReset()`.
- `deflateResetKeep()` resets counters, wrapper checksum state, and tree state without discarding allocations. `deflateReset()` also reinitializes LZ77 state through `lm_init()`.
- `deflate()` is the main driver:
  - validates stream state and flush request;
  - drains pending output via `flush_pending()`;
  - emits zlib or gzip headers incrementally, including optional gzip extra/name/comment/HCRC sections;
  - dispatches compression work to one of `deflate_stored()`, `deflate_fast()`, `deflate_slow()`, `deflate_rle()`, or `deflate_huff()`;
  - handles partial/full/sync/block flush behaviors and trailer emission on `Z_FINISH`.
- `fill_window()` loads input into the sliding window, slides the window and hash tables when needed, initializes hash chains for new bytes, and zero-fills unwritten guard bytes to keep longest-match scans safe under memory checkers.
- `longest_match()` performs bounded hash-chain search for the best backward match. The implementation is heavily optimized for common zlib invariants (`MAX_MATCH == 258`, `HASH_BITS >= 8`).
- The strategy functions differ mainly in how they generate symbols:
  - `deflate_stored()` emits uncompressed stored blocks and opportunistically copies directly from `next_in` to `next_out`.
  - `deflate_fast()` finds matches greedily with limited insertion work.
  - `deflate_slow()` uses lazy matching, comparing a previous match with the current candidate for better ratio.
  - `deflate_rle()` only emits distance-1 runs.
  - `deflate_huff()` emits literals only.
- `deflateParams()` may force a block boundary with `Z_BLOCK` before switching strategy or level, then retunes the `deflate_state`.

## Dependencies
- Internal header [sources/gcc/zlib/deflate.h](/home/sansha-2/Github/learn_compiler/sources/gcc/zlib/deflate.h:1) for `deflate_state`, constants, and tree interfaces.
- `zutil.h` transitively through `deflate.h` for allocation, assertions, checksum helpers, and basic zlib types.
- Tree-building helpers declared in `deflate.h`: `_tr_init()`, `_tr_tally()`, `_tr_flush_block()`, `_tr_flush_bits()`, `_tr_align()`, `_tr_stored_block()`.
- Checksum functions `adler32()` and, when gzip is enabled, `crc32()`.

## Integration Points
- Called by the public zlib API surface through `zlib.h`.
- Cooperates with `trees.c` for Huffman code accumulation and block emission.
- Exposes wrapper-sensitive behaviors used by gzip-oriented utilities and examples, especially `deflatePrime()`, `deflateSetDictionary()`, and gzip header support via `deflateSetHeader()`.
- `deflateCopy()` supports higher-level consumers that need to checkpoint or clone compression state.

## Risks
- The implementation relies on tight invariants and pointer arithmetic for speed; regressions around `lookahead`, `strstart`, `high_water`, or hash sliding would likely become data corruption bugs.
- `deflateParams()` and flush mode interactions are subtle. Changing state transitions can break callers that expect exact `Z_BUF_ERROR` or `Z_STREAM_END` behavior.
- The overlaid `pending_buf`/symbol-buffer design is space-efficient but easy to invalidate if symbol encoding assumptions change.
- Wrapper handling is stateful and incremental; gzip header substate mistakes can desynchronize header CRC, trailer checksum, or pending-buffer flushing.
- Several code paths have 16-bit and raw-deflate compatibility branches that are rarely exercised but still part of the contract.

## Test/Build Signals
- The file exports the canonical compressor entry points expected by zlib builds; breakage here would surface as widespread link or API regressions.
- [sources/gcc/zlib/example.c](/home/sansha-2/Github/learn_compiler/sources/gcc/zlib/example.c:1) explicitly exercises `deflate()`, `deflateParams()`, `deflateSetDictionary()`, flush behavior, and small-buffer operation against this implementation.
- Example tools such as `gzappend.c` and `gzlog.c` depend on advanced APIs from this file, especially raw deflate mode, dictionary priming, and bit priming, providing additional behavioral coverage.
