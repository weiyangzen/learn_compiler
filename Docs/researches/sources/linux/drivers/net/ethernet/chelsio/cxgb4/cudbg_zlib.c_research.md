# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cudbg_zlib.c

## Purpose

This file implements zlib compression for CUDBG entity buffers. It writes a compression header before each compressed chunk and deflates staged collector data into the final dump buffer.

## Important APIs/data structures

- `cudbg_compress_buff()` is the public compression entry point. It consumes an input `struct cudbg_buffer` and appends compressed data plus a `struct cudbg_compress_hdr` to an output buffer.
- `cudbg_get_compress_hdr()` reserves space for the per-chunk compression header in the destination buffer.
- `struct cudbg_compress_hdr` records compression ID, uncompressed size, compressed size, and reserved fields.
- zlib parameters come from `CUDBG_ZLIB_WIN_BITS`, `CUDBG_ZLIB_MEM_LVL`, and `CUDBG_ZLIB_COMPRESS_ID`.

## Control flow

Compression starts by reserving header space in `pout_buff`. The compressor initializes a `z_stream_s` with the workspace in `pdbg_init`, calls `zlib_deflateInit2()`, points `next_in` and `next_out` at the CUDBG buffers, deflates with `Z_FINISH`, ends the stream, records compressed and uncompressed sizes in the header, and advances the output offset by `total_out`.

## Dependencies

The file depends on Linux zlib, `cxgb4.h`, `cudbg_if.h`, `cudbg_lib_common.h`, and `cudbg_zlib.h`. It assumes `pdbg_init->workspace` was allocated using `cudbg_get_workspace_size()` and that the output buffer has enough room for the compression header and compressed data.

## Integration points

`cudbg_lib.c` calls `cudbg_compress_buff()` through `cudbg_do_compression()` when `cudbg_init.compress_type` is zlib. `cxgb4_cudbg.c` decides whether compression is enabled based on workspace availability and compression-buffer allocation.

## Risks

- If zlib initialization, deflate, or end fails, the function returns `CUDBG_SYSTEM_ERROR` and leaves the output offset after the reserved header unless callers discard the entity.
- There is no preflight bound for worst-case compressed expansion beyond available output size; zlib failure is the fallback signal.
- Compression headers are per chunk, so dump consumers must iterate chunks rather than assuming a single compressed stream for an entity.

## Test/build signals

Build coverage comes from `cudbg_zlib.o` in the cxgb4 Makefile. Runtime signals include successful compressed dumps, valid `CUDBG_ZLIB_COMPRESS_ID`, accurate compressed/decompressed sizes, and correct fallback to uncompressed collection if compression buffer allocation fails.
