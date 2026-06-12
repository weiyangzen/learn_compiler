# Research: sources/linux/lib/zlib_deflate/deflate.c

## Purpose
`deflate.c` is the Linux kernel's workspace-based zlib deflator core. It initializes a caller-supplied `z_stream` workspace, emits optional zlib headers/trailers, maintains the LZ77 sliding dictionary, selects the compression strategy for levels 0 through 9, and hands completed blocks to the Huffman/tree emitter in `deftree.c`.

## Important APIs/Data Structures
- Public entry points are `zlib_deflateInit2()`, `zlib_deflateReset()`, `zlib_deflate()`, `zlib_deflateEnd()`, `zlib_deflate_workspacesize()`, and `zlib_deflate_dfltcc_enabled()`.
- `deflate_workspace` overlays `deflate_state` plus window, previous-chain, hash-head, and literal/distance buffers into `strm->workspace`; with `CONFIG_ZLIB_DFLTCC`, it also embeds aligned hardware state.
- `configuration_table` maps compression level to `good_length`, lazy-match thresholds, chain limits, and the selected compressor function.
- `INSERT_STRING()`, `UPDATE_HASH()`, and `CLEAR_HASH()` maintain the rolling hash chains used by `longest_match()`.

## Control Flow
Initialization validates method, window bits, memory level, level, and strategy, then lays out all buffers inside the preallocated workspace. `zlib_deflateReset()` resets counters, pending output, adler state, Huffman trees, LZ match state, and optional DFLTCC state. `zlib_deflate()` emits a zlib header when needed, drains pending output, invokes the DFLTCC hook if it can handle the call, otherwise dispatches to `deflate_stored()`, `deflate_fast()`, or `deflate_slow()`, and finally emits the adler32 trailer on `Z_FINISH`. The compressor functions repeatedly call `fill_window()`, tally literals or matches with `zlib_tr_tally()`, and flush blocks through `zlib_tr_flush_block()` when output or block limits require it.

## Dependencies
This file depends on `<linux/zutil.h>` for zlib types, constants, adler32, memory helpers, and stream layout; `defutil.h` for `deflate_state`, block states, bit helpers, tree API declarations, and pending-buffer flushing; and optionally `../zlib_dfltcc/dfltcc_deflate.h` for s390 hardware hooks.

## Integration Points
The external kernel API is exported by `deflate_syms.c`. Tree emission is delegated to `deftree.c`, while input checksum updates use `zlib_adler32()` unless DFLTCC is active. Callers must allocate `zlib_deflate_workspacesize(windowBits, memLevel)` bytes and set `strm->workspace` before `zlib_deflateInit2()`. DFLTCC integration is intentionally macro-based so the normal deflate loop can be compiled with or without hardware acceleration.

## Risks
The workspace layout is pointer arithmetic heavy; size or alignment changes in `deflate_state` or DFLTCC structures can corrupt adjacent buffers if the sizing macros are not kept in sync. The longest-match search depends on invariants about lookahead, hash chain distance, and window sliding. Flush semantics are subtle because pending bytes, `last_flush`, and `FINISH_STATE` determine whether calls return `Z_OK`, `Z_BUF_ERROR`, or `Z_STREAM_END`.

## Test/Build Signals
Build coverage comes from `CONFIG_ZLIB_DEFLATE` and optionally `CONFIG_ZLIB_DFLTCC`. Useful behavioral tests are round-trip compression/decompression across all flush modes, raw streams via negative `windowBits`, level 0 stored output, small output buffers, `Z_FULL_FLUSH` dictionary reset, and DFLTCC enabled/disabled configurations.
