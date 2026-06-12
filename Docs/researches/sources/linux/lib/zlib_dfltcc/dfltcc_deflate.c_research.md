# Research: sources/linux/lib/zlib_dfltcc/dfltcc_deflate.c

## Purpose
`dfltcc_deflate.c` implements the s390 DFLTCC compression hook used by `zlib_deflate()`. It decides whether hardware compression is valid for the current stream, translates zlib state into the DFLTCC parameter block, invokes GDHT/CMPR instructions, and maps hardware progress back into zlib block-state results.

## Important APIs/Data Structures
- `dfltcc_can_deflate()` checks policy, compression settings, window size, strategy, and hardware function/format bits.
- `dfltcc_reset_deflate_state()` resets common DFLTCC state and initializes level/block thresholds.
- `dfltcc_deflate()` is the macro hook called from the normal deflate loop.
- Internal helpers `dfltcc_gdht()`, `dfltcc_cmpr()`, and `send_eobs()` generate dynamic tables, compress data, and manually close hardware-open blocks.

## Control Flow
The hook first falls back if DFLTCC cannot handle the stream, clearing history on full flush. When active, it handles no-input cases, forced block closure, adaptive dynamic-Huffman block thresholds, output exhaustion, input masking to block size, and final-block transitions. It sets parameter fields such as checksum type, sub-byte boundary, continuation/new-task flags, adler value, block-final flag, and table type, calls GDHT for dynamic tables when opening a block, loops on CMPR while hardware asks to continue, then restores `strm` counters, `bi_buf`, `bi_valid`, adler, message, and block continuation state.

## Dependencies
It depends on `defutil.h` for `deflate_state`, bit output, and `block_state`; `dfltcc_util.h` for the instruction wrapper and condition codes; `dfltcc_deflate.h` for hook declarations; and Linux/s390 setup headers for DFLTCC support policy.

## Integration Points
`dfltcc_deflate.h` maps `DEFLATE_HOOK` to `dfltcc_deflate()` and disables software checksum work while hardware is active. The hook shares the normal deflator pending buffer for manual EOB emission and then returns either a complete block state or `0` to let software finish special cases such as trailing empty blocks.

## Risks
Sub-byte state is fragile: hardware writes into `next_out` while software tracks `bi_buf`/`bi_valid`, and `send_eobs()` must repair pending buffer positioning after partial flushes. Fallback after hardware has consumed stream history is limited. Input masking and block-threshold logic must preserve the zlib rule that a deflate call consumes all input or all output when possible.

## Test/Build Signals
Tests should run on DFLTCC-capable s390 with level 1, 32 KiB window, default strategy, all flush types, tiny output buffers, final blocks after open non-final blocks, and full flush history reset. Builds without `CONFIG_ZLIB_DFLTCC` should compile the software-only macro path.
