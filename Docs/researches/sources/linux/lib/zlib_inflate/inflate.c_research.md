# Research: sources/linux/lib/zlib_inflate/inflate.c

## Purpose
`inflate.c` is the Linux kernel zlib decompressor core. It initializes caller-provided workspace, parses zlib/raw DEFLATE streams, decodes stored/fixed/dynamic blocks, maintains the sliding window and checksum, and optionally delegates block expansion to s390 DFLTCC hardware.

## Important APIs/Data Structures
- Public APIs are `zlib_inflate_workspacesize()`, `zlib_inflateReset()`, `zlib_inflateInit2()`, `zlib_inflate()`, `zlib_inflateEnd()`, and `zlib_inflateIncomp()`.
- `struct inflate_state` holds the state machine mode, wrapper/check state, bit accumulator, sliding window, code tables, dynamic-code lengths, and table workspace.
- `LOAD()`, `RESTORE()`, `NEEDBITS()`, `PULLBYTE()`, `DROPBITS()`, and related macros implement the local-register bitstream decoder.
- `zlib_fixedtables()` binds precomputed fixed Huffman tables from `inffixed.h`.

## Control Flow
Initialization stores `struct inflate_state` in `strm->workspace`, sets raw/zlib wrapper mode from `windowBits`, assigns the window, and resets state. `zlib_inflate()` is a resumable mode switch: it validates headers, optional dictionary IDs, block type bits, stored lengths, dynamic table descriptions, literal/length/distance codes, match copies, and final checksum. It calls `inflate_fast()` in mode `LEN` when buffers are large enough and calls the DFLTCC hook at `TYPEDO` when configured. All exits converge through `inf_leave` to restore registers, update the window, counters, checksum, and return code.

## Dependencies
The file depends on `<linux/zutil.h>`, `inftrees.h`, `inflate.h`, `inffast.h`, and `infutil.h`. With `CONFIG_ZLIB_DFLTCC`, it includes `../zlib_dfltcc/dfltcc_inflate.h` for hardware hooks; otherwise no-op macros are used.

## Integration Points
`inflate_syms.c` exports the public APIs. `inftrees.c` builds dynamic decode tables, `inffast.c` accelerates the common decode loop, `infutil.h` defines workspace layout, and `infutil.c` provides a blob decompression helper using raw mode. Callers must allocate `zlib_inflate_workspacesize()` bytes as `strm->workspace`.

## Risks
The state machine is highly resumable, so every mode must preserve enough state before returning for lack of input or output. Bit-buffer handling and `fallthrough` transitions are correctness-critical. Window update is skipped under DFLTCC, so hardware and software paths must agree on who owns history/checksum maintenance. Raw mode and zlib-wrapper mode have different header/trailer expectations.

## Test/Build Signals
Tests should include raw and zlib streams, stored/fixed/dynamic blocks, preset-dictionary header handling, invalid headers, invalid block types, bad code lengths, bad distances, checksum mismatch, `Z_PACKET_FLUSH`, `Z_BLOCK`, small buffers, and DFLTCC-enabled builds.
