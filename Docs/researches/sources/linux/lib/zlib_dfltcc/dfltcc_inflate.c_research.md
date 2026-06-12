# Research: sources/linux/lib/zlib_dfltcc/dfltcc_inflate.c

## Purpose
`dfltcc_inflate.c` implements the s390 DFLTCC expansion hook for zlib inflate. It detects whether hardware decompression is possible, handles fallback constraints, invokes XPND, and maps DFLTCC condition codes into the inflate state machine.

## Important APIs/Data Structures
- `dfltcc_can_inflate()` checks support policy and QAF bits for XPND and format 0.
- `dfltcc_reset_inflate_state()` resets common DFLTCC state.
- `dfltcc_inflate()` returns `DFLTCC_INFLATE_CONTINUE`, `DFLTCC_INFLATE_BREAK`, or `DFLTCC_INFLATE_SOFTWARE` to the macro hook in `inflate.c`.
- Internal helpers track whether hardware has already been used and perform `DFLTCC_XPND | HBT_CIRCULAR`.

## Control Flow
For unsupported flush modes (`Z_BLOCK` and `Z_PACKET_FLUSH`), the hook disables hardware before use or fails if hardware state has already consumed data. If the stream is already at the last block, it advances to checksum handling. Otherwise it validates input availability and window setup, maps inflate bit/check state into the parameter block, loops on XPND until the hardware stops returning `AGAIN`, then updates message, last-block flag, bit count, checksum, and mode. Hardware data corruption moves the software state to `BAD`; operand exhaustion returns a break action.

## Dependencies
The file depends on `inflate.h` for `struct inflate_state` and modes, `dfltcc_util.h` for the instruction wrapper, `dfltcc_inflate.h` for action types and macros, and s390 setup policy.

## Integration Points
`inflate.c` invokes this hook from `TYPEDO` after restoring local register state into the stream. `infutil.h` allocates aligned DFLTCC state and window storage. The hook bypasses software checksum and window update while active through macros in `dfltcc_inflate.h`.

## Risks
Fallback is only safe before hardware has started because the software state machine cannot reconstruct all hardware history. Flush modes that require block-boundary behavior are unsupported by DFLTCC and must be routed carefully. The hook mutates `state->mode`, `state->last`, and bit state, so any mismatch with `inflate.c` expectations can cause incorrect resume behavior.

## Test/Build Signals
Tests should exercise supported normal inflate, unsupported flush fallback before use, unsupported flush after hardware use, corrupt input with nonzero OESC, small input/output buffers, and checksum validation. Build coverage requires `CONFIG_ZLIB_DFLTCC`.
