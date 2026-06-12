# Research: sources/linux/lib/zlib_dfltcc/dfltcc_deflate.h

## Purpose
`dfltcc_deflate.h` exposes DFLTCC deflate functions and maps them into the generic zlib deflate implementation through macros.

## Important APIs/Data Structures
- Declares `dfltcc_can_deflate()`, `dfltcc_deflate()`, and `dfltcc_reset_deflate_state()`.
- Defines `DEFLATE_RESET_HOOK(strm)`, `DEFLATE_HOOK`, and `DEFLATE_NEED_CHECKSUM(strm)`.
- Uses `block_state` from the deflate internals for the hook result.

## Control Flow
There is no standalone runtime loop. The macro hooks alter `deflate.c` control flow: reset calls initialize DFLTCC state, the main compression loop gives hardware the first chance to process the stream, and software adler updates are skipped when DFLTCC can handle the stream.

## Dependencies
The header includes `dfltcc.h`, which brings in the DFLTCC parameter layout, support checks, and deflate internal types.

## Integration Points
`deflate.c` includes this header under `CONFIG_ZLIB_DFLTCC`. The hook macros are intentionally named to match software fallback definitions in `deflate.c`, keeping most compressor logic independent of the hardware option.

## Risks
Macro signature drift would break the conditional expression in `zlib_deflate()`. `DEFLATE_NEED_CHECKSUM()` must stay consistent with hardware checksum handling; otherwise adler could be double-counted or omitted.

## Test/Build Signals
Compile with `CONFIG_ZLIB_DFLTCC` to validate hook signatures. Runtime checks should compare hardware-enabled output and checksums against software deflate for supported settings.
