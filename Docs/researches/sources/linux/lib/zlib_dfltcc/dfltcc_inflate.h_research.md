# Research: sources/linux/lib/zlib_dfltcc/dfltcc_inflate.h

## Purpose
`dfltcc_inflate.h` exposes the DFLTCC inflate hook and maps it into the generic inflate state machine with compile-time macros.

## Important APIs/Data Structures
- Declares `dfltcc_reset_inflate_state()`, `dfltcc_can_inflate()`, and `dfltcc_inflate()`.
- Defines `dfltcc_inflate_action` values for continue, break, or software fallback.
- Provides `INFLATE_RESET_HOOK`, `INFLATE_TYPEDO_HOOK`, `INFLATE_NEED_CHECKSUM`, and `INFLATE_NEED_UPDATEWINDOW`.

## Control Flow
The key control flow is macro-expanded inside `inflate.c` at `TYPEDO`: if hardware can inflate, local inflate registers are restored to `strm`, `dfltcc_inflate()` runs, registers are reloaded, and the action either breaks the switch, jumps to leave, or falls through to software.

## Dependencies
It includes `dfltcc.h`, which supplies common DFLTCC structures and zlib/internal types. The macro body depends on `LOAD()`, `RESTORE()`, `ret`, and `inf_leave` names from `inflate.c`, making it tightly coupled to that function.

## Integration Points
`inflate.c` includes this header under `CONFIG_ZLIB_DFLTCC`; otherwise it defines no-op software macros. The checksum/window macros tell inflate leave/check paths whether software must update adler and sliding history.

## Risks
Because `INFLATE_TYPEDO_HOOK` references labels and local variables, small refactors in `inflate.c` can silently break compilation or semantics. The checksum/window suppression must match the conditions under which hardware has actually maintained those values.

## Test/Build Signals
A DFLTCC-enabled build validates macro coupling. Runtime comparison against software inflate confirms that hardware checksum, window history, and block-end handling are equivalent for supported streams.
