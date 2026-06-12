# Research: sources/linux/lib/decompress_inflate.c

## Purpose
This file wraps the kernel zlib inflate implementation to decompress gzip streams for kernel and initramfs users.

## Important APIs/Data Structures
The core helper is `__gunzip()`. Linked builds expose `gunzip()`, while preboot builds expose `__decompress()`. The function uses `struct z_stream_s`, zlib workspace storage, an input buffer of `GZIP_IOBUF_SIZE`, and optional caller-provided output or callback-flushed output.

## Control Flow
`__gunzip()` allocates output, input, stream, and workspace buffers as needed, installs a default failing `nofill()` when no fill callback is supplied, verifies the gzip header, skips an optional original filename field, initializes raw inflate with `zlib_inflateInit2(..., -MAX_WBITS)`, and loops reading input, inflating, and flushing produced data. It records the consumed position including the trailer, tears down zlib state, and frees temporary buffers.

## Dependencies
The file depends on zlib inflate sources or headers depending on `STATIC`, optional DFLTCC support, decompressor memory helpers, and the generic decompressor callback contract.

## Integration Points
`decompress.c` selects `gunzip()` for gzip magic. Preboot decompression includes this file directly and calls `__decompress()` with an output length. The wrapper hides zlib workspace details from generic decompression callers.

## Risks
Header parsing is intentionally minimal and rejects malformed or too-short headers. Callback mode must handle exact flush lengths. If `flush` is absent, the output buffer size may be treated as effectively unbounded in linked mode, so callers must provide safe storage. Optional filename skipping assumes the filename terminator is present in the current buffer.

## Test/Build Signals
Signals include zlib build coverage, gzip known-answer decompression, streams with filename headers, invalid magic, truncated data, flush callback failures, and comparisons between memory-buffer and streaming modes.
