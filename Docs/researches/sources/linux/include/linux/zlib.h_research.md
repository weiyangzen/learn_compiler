# Research: sources/linux/include/linux/zlib.h

## Purpose
This header declares the Linux kernel's modified zlib deflate/inflate interface. It keeps the familiar zlib stream model but requires callers to provide preallocated workspaces, adds kernel-specific flush and inflate helpers, and exposes utility routines for compressing or decompressing memory buffers.

## Important APIs/Data Structures
`z_stream` carries `next_in`, `avail_in`, `total_in`, `next_out`, `avail_out`, `total_out`, `msg`, internal `state`, caller-provided `workspace`, `data_type`, `adler`, and a reserved field. `z_streamp` is a pointer alias. Flush constants include `Z_NO_FLUSH`, `Z_PACKET_FLUSH`, `Z_SYNC_FLUSH`, `Z_FULL_FLUSH`, `Z_FINISH`, and `Z_BLOCK`. Return codes include `Z_OK`, `Z_STREAM_END`, `Z_NEED_DICT`, and negative error codes. Compression constants define levels, strategies, data types, and the `Z_DEFLATED` method.

Deflate APIs include `zlib_deflate_workspacesize()`, `zlib_deflate_dfltcc_enabled()`, `zlib_deflate()`, `zlib_deflateEnd()`, `zlib_deflateReset()`, `zlib_deflateInit2()`, the `zlib_deflateInit()` macro, and `deflateBound()`. Inflate APIs include `zlib_inflate_workspacesize()`, `zlib_inflate()`, `zlib_inflateEnd()`, `zlib_inflateReset()`, `zlib_inflateIncomp()`, `zlib_inflateInit2()`, the `zlib_inflateInit()` macro, and `zlib_inflate_blob()`.

## Control Flow
Compression callers compute a workspace size using the selected window and memory level, assign `stream->workspace`, initialize the stream, then repeatedly set input and output windows and call `zlib_deflate()` until all input and pending output are consumed. Flush values control latency, block boundaries, full synchronization points, and stream finalization; `Z_FINISH` must be repeated with more output space until `Z_STREAM_END` or an error. `zlib_deflateEnd()` tears down state, while reset reuses the state without reallocating.

Decompression callers allocate the inflate workspace, initialize with default or explicit window bits, and call `zlib_inflate()` until `Z_STREAM_END` or an error. Inflate consumes input and produces output as space permits, automatically detecting zlib or gzip wrappers for normal initialization and supporting raw/gzip-specific behavior through `windowBits` in `zlib_inflateInit2()`. `zlib_inflateIncomp()` updates the history window for incompressible data without output, supporting PPP-style use cases. `zlib_inflate_blob()` wraps initialize/decompress/cleanup for a fixed source and destination buffer.

## Dependencies
The header includes `linux/zconf.h` for zlib scalar types and default limits. It relies on an implementation-provided `struct internal_state`, kernel workspace allocation by the caller, checksum semantics through `adler`, and architecture-specific optional Deflate-Conversion Facility reporting through `zlib_deflate_dfltcc_enabled()`.

## Integration Points
Kernel filesystems, networking code, firmware/blob loaders, and compression helpers use these APIs where zlib or gzip/deflate compatibility is required. PPP deflate integrates through `Z_PACKET_FLUSH` and `zlib_inflateIncomp()`. The workspace-size functions integrate with kernel memory management by allowing all required memory to be allocated before stream initialization.

## Risks
Callers must allocate a workspace at least as large as the relevant workspace-size result and keep it alive for the stream. The stream fields `next_in`, `avail_in`, `next_out`, and `avail_out` must be updated correctly between calls or `Z_BUF_ERROR` and stalled loops can result. `Z_FULL_FLUSH` and frequent sync flushes degrade compression ratio. Raw, zlib, and gzip `windowBits` modes have different checksum and header behavior. `deflateBound()` is a conservative helper and must be paired with correct output-buffer management. The dummy `struct internal_state` exists only for compiler compatibility and should not be used by callers.

## Test/Build Signals
Build signals include default zlib parameters from `zconf.h`, explicit `zlib_deflateInit2()` and `zlib_inflateInit2()` users, and architectures with or without deflate conversion support. Runtime signals include round-trip compression/decompression, gzip and zlib wrapper detection, raw inflate modes, `Z_PACKET_FLUSH` behavior, `Z_BLOCK` boundary reporting through `data_type`, workspace sizing failures, `zlib_inflate_blob()` error returns, and reset/end lifecycle correctness.
