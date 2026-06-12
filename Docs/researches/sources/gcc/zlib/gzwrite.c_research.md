# Research: sources/gcc/zlib/gzwrite.c

## Purpose
This file implements gzip-file writing, including lazy stream initialization, buffered or direct writes, sparse logical seeks through zero filling, formatted output, flush control, parameter changes, and write-side close handling.

## Important APIs/Data Structures
- Internal helpers `gz_init`, `gz_comp`, `gz_zero`, and `gz_write` own buffer allocation, compression, zero-filling for seeks, and bulk write dispatch.
- Public entry points include `gzwrite`, `gzfwrite`, `gzputc`, `gzputs`, `gzvprintf`, `gzprintf`, `gzflush`, `gzsetparams`, and `gzclose_w`.
- The implementation uses the shared `gz_state` with an embedded `z_stream`, and it doubles the input buffer to support `gzprintf()` formatting.

## Control Flow
`gz_init()` allocates buffers and initializes `deflateInit2()` for gzip output unless transparent direct mode is requested. `gz_comp()` is the core engine: it writes raw input directly when `state->direct` is set, otherwise it repeatedly drains full or flushed deflate output to the file descriptor and resets the stream after `Z_FINISH` so another gzip member can begin later. `gz_write()` handles pending logical seeks by compressing zeros, then either stages small writes into the input buffer or compresses large caller buffers directly. Higher-level APIs wrap that core for strings, formatted output, flushing, parameter changes, and final shutdown.

## Dependencies
- `gzguts.h` for internal state and portability helpers.
- Public deflate APIs from zlib, especially `deflateInit2`, `deflate`, `deflateReset`, `deflateParams`, and `deflateEnd`.
- Low-level `write()` and `close()` for descriptor I/O.

## Integration Points
This file is the write-half of the public `gz*` API and shares construction, error management, and logical seeking conventions with `gzlib.c`. Applications reach it through `gzopen(..., "w...")`, `gzdopen()`, and the higher-level write helpers.

## Risks
- The formatted-output path depends on varied legacy `snprintf` and `vsnprintf` behavior across platforms, so truncation checks are defensive but complex.
- Logical seeks are emulated by writing zeros, which preserves the API contract but can unexpectedly grow compressed output.
- `gzsetparams()` only changes future compression behavior after flushing buffered input with the previous settings, so callers need to understand the member-local timing.

## Test/Build Signals
- The file supports both stdio-like and gzip-specific write APIs, which is a strong signal of intended library completeness.
- Conditional compilation covers pre-ANSI varargs and transparent direct mode, so successful builds validate several portability branches.
