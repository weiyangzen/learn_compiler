# Research: sources/gcc/zlib/contrib/infback9/infback9.c

## Purpose
This file implements a callback-driven `inflateBack`-style decoder for PKWare's undocumented deflate64 method 9, using a fixed 64 KiB window and zlib-style stream state.

## Important APIs/Data Structures
- Public functions: `inflateBack9Init_()`, `inflateBack9()`, `inflateBack9End()`.
- Optional generator under `MAKEFIXED`: `makefixed9()` emits `inffix9.h`.
- Internal macros encode the bit/input/output state machine: `INITBITS`, `PULL`, `PULLBYTE`, `NEEDBITS`, `BITS`, `DROPBITS`, `BYTEBITS`, `ROOM`.
- Core state types from companion headers: `struct inflate_state`, `inflate_mode`, `code`, and fixed tables from `inffix9.h`.
- Uses zlib callbacks `in_func` and `out_func`.

## Control Flow
`inflateBack9Init_()` validates zlib versioning, installs default allocators if needed, allocates `inflate_state`, and records the caller-supplied 64 KiB window buffer. `inflateBack9()` then resets stream-local state and runs a mode-driven loop over `TYPE`, `STORED`, `TABLE`, `LEN`, `DONE`, and `BAD`.

The decoder reads block headers, handles stored blocks directly, and for dynamic blocks parses code-length metadata into `state->lens`, builds Huffman tables with `inflate_table9()`, and then decodes literals or length/distance copies using either fixed or dynamic tables. Match copies can source from already-produced output or wrapped window history, and malformed encodings set `strm->msg` before transitioning to `BAD`. On success it flushes any remaining output through the callback and returns `Z_STREAM_END`; `inflateBack9End()` frees the allocated state.

## Dependencies
- Includes zlib internals `zutil.h` plus the sibling deflate64 headers.
- Requires the caller to provide a 64 KiB window buffer.
- Depends on `inflate_table9()` and the generated fixed-code tables.

## Integration Points
- Mirrors zlib's `inflateBack()` API style so callers familiar with streaming callbacks can swap in deflate64 support.
- Reuses `z_stream` allocation hooks and error-reporting fields.
- `makefixed9()` ties directly to the checked-in `inffix9.h` data file.

## Risks
- The header comments explicitly say the patch set is unsupported and not tested on 16-bit architectures.
- Because it depends on zlib internal headers and structures, upstream internal refactors can break it easily.
- Deflate64 is obscure and undocumented, so malformed-stream edge cases are harder to validate than standard deflate.

## Test/Build Signals
- Build success requires compiling alongside zlib internals, not just public headers.
- `MAKEFIXED` provides a regeneration path for `inffix9.h`, which is a consistency signal for the fixed tables.
- Runtime signals include `Z_STREAM_END` for valid input and descriptive `strm->msg` strings for block/type/code errors.
