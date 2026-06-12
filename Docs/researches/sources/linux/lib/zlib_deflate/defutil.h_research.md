# Research: sources/linux/lib/zlib_deflate/defutil.h

## Purpose
`defutil.h` is the private shared header for the kernel zlib deflator. It defines the internal stream state, Huffman tree structures, DEFLATE constants, workspace sizing macros, bit-output helpers, and the internal tree API used between `deflate.c` and `deftree.c`.

## Important APIs/Data Structures
- `deflate_state` is the central compressor state: stream pointer, pending output buffer, sliding window, hash chains, match search state, tree state, literal/distance buffers, and bit accumulator.
- `ct_data`, `tree_desc`, and `static_tree_desc` model Huffman tree nodes and descriptors.
- Workspace sizing macros compute memory for the sliding window, previous chain table, hash heads, and pending/literal overlay.
- Inline helpers include `bi_reverse()`, `bi_flush()`, `bi_windup()`, `zlib_tr_send_bits()`, and `flush_pending()`.
- `block_state` describes the compressor function result: need more input/output, block done, finish started, or finish done.

## Control Flow
The header itself has no top-level runtime loop, but its macros and inline functions are used directly in compression control flow. `flush_pending()` drains bit-aligned pending bytes into `strm->next_out`, updates stream counters, and resets `pending_out` when empty. Bit helpers accumulate low-order-first DEFLATE bits and flush whole bytes or words when possible.

## Dependencies
It includes `<linux/zutil.h>` for basic zlib types, constants, and memory routines. With `CONFIG_ZLIB_DFLTCC`, its sizing macros coordinate with DFLTCC page alignment requirements used by `deflate.c`.

## Integration Points
This header is included by `deflate.c`, `deftree.c`, and DFLTCC deflate support. It is the ABI between the LZ77 front end and Huffman back end, and DFLTCC depends on the `deflate_state` layout to place hardware state immediately after it through `GET_DFLTCC_STATE()`.

## Risks
Because this header defines private layout, changes ripple into workspace sizing, DFLTCC alignment, tree code, and compressor dispatch. The pending buffer/literal-distance overlay is intentionally compact but fragile. `send_bits()` and bit-buffer helpers assume callers respect maximum bit lengths and buffer capacity.

## Test/Build Signals
Compile failures in zlib deflate, DFLTCC, or tree code expose layout/API drift. Runtime signals include correct stream counters after partial output, correct adler trailer production, and successful compression under small `avail_out` values that exercise `flush_pending()`.
