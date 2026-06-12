# Research: sources/linux/lib/zlib_inflate/infutil.c

## Purpose
`infutil.c` provides `zlib_inflate_blob()`, a convenience helper that allocates zlib inflate workspace, decompresses a raw DEFLATE blob into a caller buffer, and returns either the decompressed byte count or a negative errno-style error.

## Important APIs/Data Structures
- `zlib_inflate_blob(void *gunzip_buf, unsigned int sz, const void *buf, unsigned int len)` is the only function in this file.
- It uses `struct z_stream_s`, `zlib_inflate_workspacesize()`, `zlib_inflateInit2()`, `zlib_inflate()`, and `zlib_inflateEnd()`.

## Control Flow
The helper allocates a stream structure and workspace with `kmalloc`, points input and output fields at the supplied buffers, initializes inflate with `-MAX_WBITS` for raw DEFLATE, runs `zlib_inflate(..., Z_FINISH)`, converts `Z_STREAM_END` to the number of output bytes, maps other outcomes to `-EINVAL`, frees workspace and stream, and returns.

## Dependencies
It includes `<linux/zutil.h>`, `<linux/errno.h>`, `<linux/slab.h>`, and `<linux/vmalloc.h>`. It relies on the streaming inflate API implemented in `inflate.c`.

## Integration Points
`inflate_syms.c` exports `zlib_inflate_blob()` for kernel consumers that already stripped gzip headers and need one-shot raw decompression. The helper is separate from the hot inflate path because it performs allocations.

## Risks
The comment notes gzip headers must already be stripped; passing a full gzip stream will fail because raw mode is used. The output buffer size is fixed, and any stream that does not finish exactly within the provided buffers returns `-EINVAL`. Allocation failures return `-ENOMEM`.

## Test/Build Signals
Tests should cover valid raw DEFLATE, too-small output buffers, malformed input, full gzip input with headers still present, and allocation-failure injection. Build coverage comes with `CONFIG_ZLIB_INFLATE`.
