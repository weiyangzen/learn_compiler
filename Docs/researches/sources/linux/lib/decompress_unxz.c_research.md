# Research: sources/linux/lib/decompress_unxz.c

## Purpose
This file wraps the XZ decoder for kernel decompression. It supports single-call decompression when full input and output buffers are available and multi-call streaming when `fill` or `flush` callbacks are used.

## Important APIs/Data Structures
The main entry is `unxz()`, with `__decompress()` in preboot mode. It uses `struct xz_buf` for input/output positions, `struct xz_dec` decoder state, and `enum xz_ret` result codes. In preboot-support sections it supplies small local helpers such as `memeq`, `memzero`, and `memmove` when needed.

## Control Flow
`unxz()` initializes CRC support when required, zeros consumed input accounting, chooses `XZ_SINGLE` for direct memory mode or `XZ_DYNALLOC` for streaming mode, prepares output and input buffers, then either runs one `xz_dec_run()` call or loops refilling input, running the decoder, and flushing produced output. It updates `in_used`, releases decoder and temporary buffers, maps XZ return codes to error messages, and returns 0 only on `XZ_STREAM_END`.

## Dependencies
The file depends on XZ decoder sources or headers, decompressor memory helpers, optional internal CRC32, and callback-based I/O. In preboot mode it includes the needed XZ implementation files directly.

## Integration Points
`decompress.c` selects `unxz()` for XZ magic when enabled. Architecture-specific preboot code calls `__decompress()` when `XZ_PREBOOT` is defined.

## Risks
Single-call mode assumes the provided output buffer is large enough because `out_size` is set to the maximum size value. Streaming mode hides some decoder errors if a flush failure overwrites `ret` with `XZ_BUF_ERROR`. Callers must treat nonzero return as failure and inspect error callbacks for detail.

## Test/Build Signals
Signals include XZ single-buffer and streaming decompression tests, invalid format, unsupported options, corrupt data, truncated input, flush failures, internal CRC builds, and preboot include builds.
